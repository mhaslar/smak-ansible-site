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
