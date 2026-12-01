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
