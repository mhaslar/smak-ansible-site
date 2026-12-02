# Odpovědi k úkolu – Ansible a cowsay

## 12. Proč byl výstup tasku někdy `ok` a jindy `changed`

Ansible moduly jsou idempotentní. Každý task nejdřív zjistí aktuální stav serveru a porovná ho s požadovaným stavem v playbooku:

- **`ok` (zelená)** – stav už odpovídá, modul nic nedělá,
- **`changed` (žlutá)** – stav se liší, modul na serveru provedl změnu.

### První běh – `ansible-playbook -K --diff playbooks/cowsay.yml`

Výsledek: `ok=3 changed=2`

| Task | Výstup | Proč |
|---|---|---|
| Gathering Facts | ok | jen sbírá informace o serveru, nic nemění |
| Add the EPEL repository | changed | EPEL na serveru už byl z předchozího cvičení (balíček `epel-release`), ale `/etc/yum.repos.d/epel.repo` neodpovídal přesně definici v playbooku – `--diff` ukázal jiný `gpgkey` a navíc volby `countme`, `metadata_expire` a `repo_gpgcheck`, takže ho modul přepsal |
| Install the cowsay package | changed | balíček ještě nebyl nainstalovaný, modul ho nainstaloval |

### Druhý běh – `ansible-playbook -K --diff site.yml`

`site.yml` importuje stejný playbook. Výsledek: `ok=3 changed=0`

Všechny tasky jsou `ok`: soubor repozitáře i balíček cowsay už po prvním běhu odpovídaly požadovanému stavu, takže nebylo co měnit.

Opakované spuštění stejného playbooku tedy nic nerozbije ani nezdvojí, jen dorovná to, co se od požadovaného stavu odchýlilo. Proto lze `site.yml` spouštět opakovaně (např. periodicky pro nápravu odchylek).

---

# Odpovědi k úkolu – správa uživatelů

- Proměnné: [`inventory/host_vars/smak/users.yml`](inventory/host_vars/smak/users.yml) – jméno uživatele (`users_name`) a seznam SSH klíčů (`users_ssh_keys`)
- Playbook: [`playbooks/users.yml`](playbooks/users.yml), importovaný v [`site.yml`](site.yml)

Použité moduly:

- `ansible.builtin.user` – definuje uživatele, `update_password: on_create` zajistí, že se heslo nemění,
- `ansible.posix.authorized_key` s `exclusive: true` – na serveru zůstanou jen klíče ze seznamu, ostatní se odstraní.

Před spuštěním jsem zkontroloval `~/.ssh/authorized_keys` na serveru – byl tam jediný klíč a ten je v seznamu, takže `exclusive` nemůže odříznout přístup.

### První běh – `ansible-playbook -K --diff playbooks/users.yml`

```
PLAY [Manage user accounts] ****************************************************

TASK [Gathering Facts] *********************************************************
ok: [smak]

TASK [Define the user] *********************************************************
ok: [smak]

TASK [Set the authorized SSH keys of the user] *********************************
ok: [smak]

PLAY RECAP *********************************************************************
smak                       : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Všechny tasky jsou `ok` a `--diff` nic nevypsal: uživatel `acshasa` na serveru už existoval (včetně skupiny `wheel`) a jeho `authorized_keys` obsahoval přesně klíč ze seznamu. Stav tedy už odpovídal definici a nebylo co měnit.

### Druhý běh – ověření idempotence

```
PLAY RECAP *********************************************************************
smak                       : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

Opakovaný běh opět `changed=0` – playbook je idempotentní.

---

# Odpovědi k úkolu – Samba

- Playbook: [`playbooks/samba.yml`](playbooks/samba.yml), importovaný v [`site.yml`](site.yml)
- Šablona konfigurace: [`playbooks/templates/smb.conf.j2`](playbooks/templates/smb.conf.j2)
- Proměnné: [`inventory/host_vars/smak/samba.yml`](inventory/host_vars/smak/samba.yml)

Co playbook dělá (jen specializované moduly, žádný `command`/`shell`):

1. nainstaluje `samba` a `samba-client` (`ansible.builtin.dnf`),
2. vytvoří uživatele `sambauser` jen pro Sambu – bez domovského adresáře (`create_home: false`, home `/nonexistent`), shell `/sbin/nologin`, zamčené systémové heslo (`ansible.builtin.user`),
3. nastaví SELinux kontext `samba_share_t` pro `/srv/samba` trvale (`community.general.sefcontext`) i hned na adresáře (`ansible.builtin.file` se `setype`),
4. vytvoří sdílené složky ze seznamu `samba_shares`,
5. vygeneruje `/etc/samba/smb.conf` z Jinja2 šablony a před zápisem ho ověří přes `testparm`; při změně restartuje Sambu (handler),
6. zapne a spustí službu `smb`,
7. přiřadí sítě TUL (`2001:718:1c01::/48`, `147.230.0.0/16`) do firewalld zóny `home` a povolí v ní službu `samba` – Samba je tak dostupná jen ze sítě TUL (`ansible.posix.firewalld`).

Sdílené složky jsou definované jako list of dictionaries v proměnné `samba_shares`. Šablona je projde `for` cyklem: z `name` udělá sekci `[name]` a všechny ostatní klíče vypíše jako `klíč = hodnota`. Hodnoty, které se mohou na jiném serveru lišit (workgroup, uživatel, kořen sdílení, povolené sítě, zóna firewallu, sdílené složky), jsou v proměnných.

Heslo Samba uživatele v repozitáři není – nastavuje se ručně: `sudo smbpasswd -a sambauser`.

## Běhy playbooku – `ansible-playbook -K --diff playbooks/samba.yml`

### 1. běh

```

PLAY [Set up the Samba server] *************************************************

TASK [Gathering Facts] *********************************************************
ok: [smak]

TASK [Install the Samba packages] **********************************************
changed: [smak]

TASK [Create the Samba-only user without a home directory and shell] ***********
changed: [smak]

TASK [Set the SELinux file context of the shared folders persistently] *********
# Addition to semanage file context mappings
+/srv/samba(/.*)?      a      system_u:object_r:samba_share_t:s0
changed: [smak]

TASK [Create the base directory of the shared folders] *************************
--- before
+++ after
@@ -3,8 +3,8 @@
     "secontext": [
         "unconfined_u",
         "object_r",
-        "var_t",
+        "samba_share_t",
         "s0"
     ],
-    "state": "absent"
+    "state": "directory"
 }

changed: [smak]

TASK [Create the shared folders] ***********************************************
--- before
+++ after
@@ -1,7 +1,7 @@
 {
-    "group": 0,
-    "mode": "0755",
-    "owner": 0,
+    "group": 1001,
+    "mode": "0770",
+    "owner": 1001,
     "path": "/srv/samba/data",
-    "state": "absent"
+    "state": "directory"
 }

changed: [smak] => (item=data)
--- before
+++ after
@@ -1,7 +1,7 @@
 {
-    "group": 0,
-    "mode": "0755",
-    "owner": 0,
+    "group": 1001,
+    "mode": "0770",
+    "owner": 1001,
     "path": "/srv/samba/archive",
-    "state": "absent"
+    "state": "directory"
 }

changed: [smak] => (item=archive)

TASK [Generate the Samba configuration] ****************************************
--- before: /etc/samba/smb.conf
+++ after: smb.conf.j2
@@ -1,45 +1,31 @@
-# See smb.conf.example for a more detailed config file or
-# read the smb.conf manpage.
-# Run 'testparm' to verify the config is correct after
-# you modified it.
-#
-# Note:
-# SMB1 is disabled by default. This means clients without support for SMB2 or
-# SMB3 are no longer able to connect to smbd (by default).
+# Ansible managed
 
 [global]
-	workgroup = SAMBA
+	workgroup = WORKGROUP
+	server string = Samba server on %h
 	security = user
+	passdb backend = tdbsam
+	map to guest = never
+	server min protocol = SMB2
 
-	passdb backend = tdbsam
+	# No printer sharing
+	load printers = no
+	printing = bsd
+	printcap name = /dev/null
+	disable spoolss = yes
 
-	printing = cups
-	printcap name = cups
-	load printers = yes
-	cups options = raw
+[data]
+	comment = Read-write data of the Samba user
+	path = /srv/samba/data
+	valid users = sambauser
+	read only = no
+	browseable = yes
+	create mask = 0660
+	directory mask = 0770
 
-	# Install samba-usershares package for support
-	include = /etc/samba/usershares.conf
-
-[homes]
-	comment = Home Directories
-	valid users = %S, %D%w%S
-	browseable = No
-	read only = No
-	inherit acls = Yes
-
-[printers]
-	comment = All Printers
-	path = /var/tmp
-	printable = Yes
-	create mask = 0600
-	browseable = No
-
-[print$]
-	comment = Printer Drivers
-	path = /var/lib/samba/drivers
-	# printadmin is a local group
-	write list = printadmin root
-	force group = printadmin
-	create mask = 0664
-	directory mask = 0775
+[archive]
+	comment = Read-only archive
+	path = /srv/samba/archive
+	valid users = sambauser
+	read only = yes
+	browseable = yes

changed: [smak]

TASK [Enable and start Samba] **************************************************
changed: [smak]

TASK [Allow Samba through the firewall from the allowed networks only] *********
changed: [smak] => (item=2001:718:1c01::/48)
changed: [smak] => (item=147.230.0.0/16)

RUNNING HANDLER [Restart Samba] ************************************************
changed: [smak]

PLAY RECAP *********************************************************************
smak                       : ok=10   changed=9    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

### 2. běh

```
PLAY RECAP *********************************************************************
smak                       : ok=9    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

### Oprava firewallu a 3. běh

Při testu z Macu přes VPN bylo spojení na port 445 odmítnuté. Příčina: na serveru už byla firewalld zóna `home`, do které jsou přiřazené sítě TUL jako zdroje. Zóna podle zdrojové adresy má přednost před zónou rozhraní, takže provoz z TUL šel přes zónu `home` a rich rules v zóně `public` se na něj vůbec neuplatnily. Playbook jsem upravil tak, aby povolil Sambu v zóně, kam sítě TUL patří (proměnná `samba_firewall_zone`), a staré rich rules jsem jednorázově odstranil.

```
TASK [Assign the allowed networks to the Samba firewall zone] ******************
ok: [smak] => (item=2001:718:1c01::/48)
ok: [smak] => (item=147.230.0.0/16)

TASK [Allow Samba in the Samba firewall zone] **********************************
changed: [smak]

PLAY RECAP *********************************************************************
smak                       : ok=10   changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

### 4. běh – idempotence

```
PLAY RECAP *********************************************************************
smak                       : ok=10   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

## Test

Na serveru:

```
$ getent passwd sambauser
sambauser:x:1001:1001:Samba-only user:/nonexistent:/sbin/nologin
$ sudo su - sambauser -c id
This account is currently not available.
$ smbclient //localhost/data -U sambauser -c "put /etc/os-release test.txt; ls"
putting file /etc/os-release as \test.txt
  test.txt                            A      589  Tue Dec  1 23:09:53 2026
```

Z Macu přes VPN TUL:

```
$ smbutil view '//WORKGROUP;sambauser@smak.nti.tul.cz'
Share                                           Type    Comments
-------------------------------
archive                                         Disk    Read-only archive
data                                            Disk    Read-write data of the Samba user
IPC$                                            Pipe    IPC Service (Samba server on smak)

3 shares listed
```

---

# Odpovědi k úkolu – NFS

Soubory v repozitáři:

- NFS server: [`playbooks/nfs-server.yml`](playbooks/nfs-server.yml)
- NFS klient: [`playbooks/nfs-client.yml`](playbooks/nfs-client.yml)
- Šablona exportu: [`playbooks/templates/nfs.exports.j2`](playbooks/templates/nfs.exports.j2)
- Proměnné: [`inventory/host_vars/smak/nfs.yml`](inventory/host_vars/smak/nfs.yml)
- Oba playbooky jsou importované v [`site.yml`](site.yml)

## Simulace druhého stroje

Kolegu do dvojice se mi nepodařilo sehnat, proto jsem obě role simuloval:

- **smak jako NFS server** – exportuje `/srv/nfs/share` sítím TUL,
- **smak jako NFS klient** – připojí si přes NFS (NFSv4.2 po IPv6) svůj vlastní export do `/mnt/nfs/smak`; klientský playbook je stejný, jako by se připojoval ke kolegovi – stačí změnit `src` v proměnné `nfs_mounts`,
- **Mac jako druhý klient** – připojil se k serveru přes VPN TUL. Opačný směr (Mac jako server) nejde, protože smak se na adresu Macu ve VPN nedostane.

## Co playbooky dělají

Server (`nfs-server.yml`):

1. nainstaluje `nfs-utils` (`ansible.builtin.dnf`),
2. vytvoří adresář `/srv/nfs/share` s právy `1777` (`ansible.builtin.file`) – zapisovat může kdokoli, protože UID klienta na serveru nemusí existovat; sticky bit brání mazání cizích souborů,
3. vygeneruje `/etc/exports.d/ansible.exports` z Jinja2 šablony (`ansible.builtin.template`) – sítě a volby exportu jsou v seznamu `nfs_export_clients`,
4. zapne a spustí `nfs-server` (`ansible.builtin.systemd_service`),
5. povolí službu `nfs` ve firewalld zóně sítí TUL (`ansible.posix.firewalld`).

Po změně exportu se spustí handler `exportfs -ra` – pro `exportfs` neexistuje Ansible modul, proto jediný přímý příkaz.

Klient (`nfs-client.yml`):

1. nainstaluje `nfs-utils`,
2. připojí vzdálené adresáře ze seznamu `nfs_mounts` trvale včetně záznamu ve `/etc/fstab` (`ansible.posix.mount`, `state: mounted`); modul si přípojný bod vytvoří sám.

## Běhy Ansible – `ansible-playbook -K --diff playbooks/nfs-server.yml playbooks/nfs-client.yml`

### 1. běh

```

PLAY [Set up the NFS server] ***************************************************

TASK [Gathering Facts] *********************************************************
ok: [smak]

TASK [Install the NFS server packages] *****************************************
changed: [smak]

TASK [Create the exported directory] *******************************************
--- before
+++ after
@@ -1,5 +1,5 @@
 {
-    "mode": "0755",
+    "mode": "01777",
     "path": "/srv/nfs/share",
-    "state": "absent"
+    "state": "directory"
 }

changed: [smak]

TASK [Configure the export of the directory] ***********************************
--- before
+++ after: nfs.exports.j2
@@ -0,0 +1,3 @@
+# Ansible managed
+/srv/nfs/share 2001:718:1c01::/48(rw,sync,root_squash,no_subtree_check) 147.230.0.0/16(rw,sync,root_squash,no_subtree_check)
+

changed: [smak]

TASK [Enable and start the NFS server] *****************************************
changed: [smak]

TASK [Allow NFS in the firewall zone of the client networks] *******************
changed: [smak]

RUNNING HANDLER [Reload the NFS exports] ***************************************
changed: [smak]

PLAY RECAP *********************************************************************
smak                       : ok=7    changed=6    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

PLAY [Set up the NFS client] ***************************************************

TASK [Gathering Facts] *********************************************************
ok: [smak]

TASK [Install the NFS client packages] *****************************************
ok: [smak]

TASK [Mount the remote NFS directories] ****************************************
changed: [smak] => (item=smak.nti.tul.cz:/srv/nfs/share -> /mnt/nfs/smak)

PLAY RECAP *********************************************************************
smak                       : ok=10   changed=7    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

### 2. běh – idempotence

```

PLAY [Set up the NFS server] ***************************************************

TASK [Gathering Facts] *********************************************************
ok: [smak]

TASK [Install the NFS server packages] *****************************************
ok: [smak]

TASK [Create the exported directory] *******************************************
ok: [smak]

TASK [Configure the export of the directory] ***********************************
ok: [smak]

TASK [Enable and start the NFS server] *****************************************
ok: [smak]

TASK [Allow NFS in the firewall zone of the client networks] *******************
ok: [smak]

PLAY RECAP *********************************************************************
smak                       : ok=6    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

PLAY [Set up the NFS client] ***************************************************

TASK [Gathering Facts] *********************************************************
ok: [smak]

TASK [Install the NFS client packages] *****************************************
ok: [smak]

TASK [Mount the remote NFS directories] ****************************************
ok: [smak] => (item=smak.nti.tul.cz:/srv/nfs/share -> /mnt/nfs/smak)

PLAY RECAP *********************************************************************
smak                       : ok=9    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

## Test – smak jako klient

```
$ cat /etc/exports.d/ansible.exports
# Ansible managed
/srv/nfs/share 2001:718:1c01::/48(rw,sync,root_squash,no_subtree_check) 147.230.0.0/16(rw,sync,root_squash,no_subtree_check)

$ findmnt /mnt/nfs/smak
TARGET        SOURCE                         FSTYPE OPTIONS
/mnt/nfs/smak smak.nti.tul.cz:/srv/nfs/share nfs4   rw,relatime,vers=4.2,rsize=131072,wsize=131072,namlen=255,hard,fatal_neterrors=none,proto=tcp6,timeo=600,retrans=2,sec=sys,clientaddr=2001:718:1c01:21:250:56ff:fe8e:6459,local_lock=none,addr=2001:718:1c01:21:250:56ff:fe8e:6459
$ grep nfs /etc/fstab
smak.nti.tul.cz:/srv/nfs/share /mnt/nfs/smak nfs4 rw,nfsvers=4.2,_netdev 0 0
$ id
uid=1000(acshasa) gid=1000(acshasa) groups=1000(acshasa),10(wheel) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
$ echo "hello from the client" > /mnt/nfs/smak/from-client.txt
$ mkdir /mnt/nfs/smak/dir && mv /mnt/nfs/smak/from-client.txt /mnt/nfs/smak/dir/
$ ls -ln /srv/nfs/share/dir   # on the server side
total 4
-rw-r--r--. 1 1000 1000 22 Dec  2 07:32 from-client.txt
$ cat /srv/nfs/share/dir/from-client.txt
hello from the client
```

Soubor zapsaný přes NFS připojení je na serveru v exportovaném adresáři a patří UID 1000 (`acshasa`).

## Test – Mac jako druhý klient (UID 501)

```
$ sudo mount -t nfs -o vers=4,resvport smak.nti.tul.cz:/srv/nfs/share ~/nfs-smak
$ ls -ln (on the Mac)
~/nfs-smak:
total 0
drwxr-xr-x  2 1000  1000  29 Dec  2 07:32 dir

~/nfs-smak/dir:
total 1
-rw-r--r--  1 1000  1000  22 Dec  2 07:32 from-client.txt
$ cat dir/from-client.txt
hello from the client
$ echo "hello from the Mac" > from-mac.txt
$ echo "appended from the Mac" >> dir/from-client.txt
zsh: permission denied: ~/nfs-smak/dir/from-client.txt
--- on the server:
$ ls -ln /srv/nfs/share /srv/nfs/share/dir
/srv/nfs/share:
total 4
drwxr-xr-x. 2 1000 1000 29 Dec  2 07:32 dir
-rw-r--r--. 1  501   20 19 Dec  2 07:34 from-mac.txt

/srv/nfs/share/dir:
total 4
-rw-r--r--. 1 1000 1000 22 Dec  2 07:32 from-client.txt
$ cat /srv/nfs/share/from-mac.txt /srv/nfs/share/dir/from-client.txt
hello from the Mac
hello from the client
$ sudo umount (Mac)
```

Na tomhle je vidět mapování podle numerického UID: uživatel na Macu má UID 501, které na serveru neexistuje. Do kořene exportu (`1777`) zapsat mohl – soubor `from-mac.txt` je na serveru vlastněný UID 501 / GID 20, i když takový účet na serveru není. Do souboru `dir/from-client.txt`, který patří UID 1000 s právy `644`, zapsat nemohl („permission denied“) – server s ním zachází jako s cizím uživatelem. Kdyby měl uživatel na obou strojích stejné UID (1000), měl by k souborům stejná práva jako lokálně.

---

# Odpovědi k úkolu – role pro Docker

Soubory v repozitáři:

- Role: [`roles/docker/`](roles/docker/)
  - [`tasks/main.yml`](roles/docker/tasks/main.yml) – tasky podle manuální instalace pro RHEL (https://docs.docker.com/engine/install/rhel/#install-using-the-repository)
  - [`handlers/main.yml`](roles/docker/handlers/main.yml) – restart Dockeru
  - [`defaults/main.yml`](roles/docker/defaults/main.yml) – výchozí hodnoty, které lze přebít (repozitář, kanál, balíčky, uživatelé, volby daemona)
  - [`vars/main.yml`](roles/docker/vars/main.yml) – konstanty a odvozené hodnoty, které se měnit nemají (URL repozitáře odvozená z defaults, GPG klíč a jeho otisk, konfliktní balíčky)
  - [`meta/main.yml`](roles/docker/meta/main.yml)
- Playbook: [`playbooks/docker.yml`](playbooks/docker.yml), importovaný v [`site.yml`](site.yml)
- Hodnoty pro smak: [`inventory/host_vars/smak/docker.yml`](inventory/host_vars/smak/docker.yml)
- Kolekce `community.docker` přidaná do [`requirements.yml`](requirements.yml)

Role (všechny proměnné s prefixem `docker_`):

1. odinstaluje konfliktní balíčky (`docker`, `podman`, `runc`, …),
2. importuje GPG klíč Dockeru a ověří jeho oficiální otisk (`ansible.builtin.rpm_key`),
3. přidá repozitář Dockeru (`ansible.builtin.yum_repository`) – místo `dnf config-manager --add-repo` z návodu,
4. nainstaluje `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin`,
5. nainstaluje `python3-requests`, který potřebují moduly `community.docker`,
6. pokud jsou zadané volby daemona, zapíše `/etc/docker/daemon.json`,
7. zapne a spustí službu `docker`,
8. přidá uživatele ze seznamu do skupiny `docker` (post-install krok z návodu).

Změna balíčků nebo konfigurace spustí handler pro restart Dockeru; na konci role je `flush_handlers`, aby se nová konfigurace uplatnila dřív, než playbook spustí kontejnery.

Pro smak je v host_vars uživatel `acshasa` ve skupině `docker` a omezení velikosti logů kontejnerů (na serveru je malý disk).

Playbook použije roli, spustí kontejner `nginxdemos/hello` (`community.docker.docker_container`) s portem 80 vystaveným jako 8080 a povolí port 8080 ve firewalld zóně `home`, kam patří sítě TUL – web je tak dostupný jen z TUL.

## Běhy Ansible – `ansible-playbook -K --diff playbooks/docker.yml`

### 1. běh

```

PLAY [Install Docker and run the demo container] *******************************

TASK [Gathering Facts] *********************************************************
ok: [smak]

TASK [docker : Uninstall the conflicting packages] *****************************
ok: [smak]

TASK [docker : Import the Docker GPG key] **************************************
changed: [smak]

TASK [docker : Add the Docker repository] **************************************
--- before: /etc/yum.repos.d/docker-ce.repo
+++ after: /etc/yum.repos.d/docker-ce.repo
@@ -0,0 +1,7 @@
+[docker-ce-stable]
+baseurl = https://download.docker.com/linux/rhel/$releasever/$basearch/stable
+enabled = 1
+gpgcheck = 1
+gpgkey = https://download.docker.com/linux/rhel/gpg
+name = Docker CE Stable - $basearch
+

changed: [smak]

TASK [docker : Install the Docker Engine packages] *****************************
changed: [smak]

TASK [docker : Install the Python packages for the Ansible Docker modules] *****
ok: [smak]

TASK [docker : Create the Docker configuration directory] **********************
ok: [smak]

TASK [docker : Configure the Docker daemon] ************************************
--- before
+++ after: /etc/docker/daemon.json
@@ -0,0 +1,7 @@
+{
+    "log-driver": "json-file",
+    "log-opts": {
+        "max-file": "3",
+        "max-size": "10m"
+    }
+}

changed: [smak]

TASK [docker : Enable and start Docker] ****************************************
changed: [smak]

TASK [docker : Add the users to the docker group] ******************************
changed: [smak] => (item=acshasa)

TASK [docker : Restart Docker now if needed] ***********************************

RUNNING HANDLER [docker : Restart Docker] **************************************
changed: [smak]

TASK [Run the demo web container] **********************************************
--- before
+++ after
@@ -1,4 +1,4 @@
 {
-    "exists": false,
-    "running": false
+    "exists": true,
+    "running": true
 }

changed: [smak]

TASK [Allow the demo web port in the firewall zone of the TUL networks] ********
changed: [smak]

PLAY RECAP *********************************************************************
smak                       : ok=13   changed=9    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

### 2. běh

```

PLAY [Install Docker and run the demo container] *******************************

TASK [Gathering Facts] *********************************************************
ok: [smak]

TASK [docker : Uninstall the conflicting packages] *****************************
ok: [smak]

TASK [docker : Import the Docker GPG key] **************************************
ok: [smak]

TASK [docker : Add the Docker repository] **************************************
ok: [smak]

TASK [docker : Install the Docker Engine packages] *****************************
ok: [smak]

TASK [docker : Install the Python packages for the Ansible Docker modules] *****
ok: [smak]

TASK [docker : Create the Docker configuration directory] **********************
ok: [smak]

TASK [docker : Configure the Docker daemon] ************************************
ok: [smak]

TASK [docker : Enable and start Docker] ****************************************
ok: [smak]

TASK [docker : Add the users to the docker group] ******************************
ok: [smak] => (item=acshasa)

TASK [docker : Restart Docker now if needed] ***********************************

TASK [Run the demo web container] **********************************************
ok: [smak]

TASK [Allow the demo web port in the firewall zone of the TUL networks] ********
ok: [smak]

PLAY RECAP *********************************************************************
smak                       : ok=12   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

### Oprava pro IPv6 a 3. běh

`curl` z mého stroje se po 2. běhu nepřipojil. Docker port vystavil jen na IPv4 (`0.0.0.0:8080`), protože výchozí síť Dockeru nemá IPv6 – smak má ale jen IPv6. Do host_vars jsem přidal seznam adres `docker_hello_bind_addresses` (`0.0.0.0` a `[::]`) a playbook z něj skládá mapování portů (`0.0.0.0:8080:80` a `[::]:8080:80`). Na IPv6 pak provoz do kontejneru předává `docker-proxy` a prochází firewalld, takže pravidlo pro sítě TUL platí.

```

PLAY [Install Docker and run the demo container] *******************************

TASK [Gathering Facts] *********************************************************
ok: [smak]

TASK [docker : Uninstall the conflicting packages] *****************************
ok: [smak]

TASK [docker : Import the Docker GPG key] **************************************
ok: [smak]

TASK [docker : Add the Docker repository] **************************************
ok: [smak]

TASK [docker : Install the Docker Engine packages] *****************************
ok: [smak]

TASK [docker : Install the Python packages for the Ansible Docker modules] *****
ok: [smak]

TASK [docker : Create the Docker configuration directory] **********************
ok: [smak]

TASK [docker : Configure the Docker daemon] ************************************
ok: [smak]

TASK [docker : Enable and start Docker] ****************************************
ok: [smak]

TASK [docker : Add the users to the docker group] ******************************
ok: [smak] => (item=acshasa)

TASK [docker : Restart Docker now if needed] ***********************************

TASK [Run the demo web container] **********************************************
--- before
+++ after
@@ -4,6 +4,10 @@
             {
                 "HostIp": "0.0.0.0",
                 "HostPort": "8080"
+            },
+            {
+                "HostIp": "::",
+                "HostPort": "8080"
             }
         ]
     },

changed: [smak]

TASK [Allow the demo web port in the firewall zone of the TUL networks] ********
ok: [smak]

PLAY RECAP *********************************************************************
smak                       : ok=12   changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

### 4. běh – idempotence

```

PLAY [Install Docker and run the demo container] *******************************

TASK [Gathering Facts] *********************************************************
ok: [smak]

TASK [docker : Uninstall the conflicting packages] *****************************
ok: [smak]

TASK [docker : Import the Docker GPG key] **************************************
ok: [smak]

TASK [docker : Add the Docker repository] **************************************
ok: [smak]

TASK [docker : Install the Docker Engine packages] *****************************
ok: [smak]

TASK [docker : Install the Python packages for the Ansible Docker modules] *****
ok: [smak]

TASK [docker : Create the Docker configuration directory] **********************
ok: [smak]

TASK [docker : Configure the Docker daemon] ************************************
ok: [smak]

TASK [docker : Enable and start Docker] ****************************************
ok: [smak]

TASK [docker : Add the users to the docker group] ******************************
ok: [smak] => (item=acshasa)

TASK [docker : Restart Docker now if needed] ***********************************

TASK [Run the demo web container] **********************************************
ok: [smak]

TASK [Allow the demo web port in the firewall zone of the TUL networks] ********
ok: [smak]

PLAY RECAP *********************************************************************
smak                       : ok=12   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

## Test z mého stroje (přes VPN TUL)

```
$ curl -I http://smak.nti.tul.cz:8080
HTTP/1.1 200 OK
Server: nginx/1.29.1
Date: Wed, 02 Dec 2026 07:38:37 GMT
Content-Type: text/html
Connection: keep-alive
Expires: Wed, 02 Dec 2026 07:38:36 GMT
Cache-Control: no-cache

```
