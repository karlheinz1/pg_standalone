# PostgreSQL primary + standby with pgBackRest (backup from standby) on RHEL 9

Ansible project that builds

* a two-node PostgreSQL cluster (primary + standby) with streaming replication and
  pgBackRest backups taken **from the standby**, and
* any number of **standalone servers** (no standby; the sample inventory has two)
  that are backed up into the same pgBackRest repository, one stanza per server.

> Status: written and syntax-checked (YAML and Jinja parse), but **not yet run
> against real RHEL 9 hosts**. Run it on a test pair first.

---

## 1. Architecture

```
                         SSH as OS user "postgres" (ed25519, both directions)
   +-------------------------+  <------------------------------>  +------------------------------+
   | PRIMARY  (pg_primary)   |                                     | STANDBY  (pg_standby)        |
   |                         |        streaming replication        |                              |
   |  PostgreSQL 16 (rw)     | ----------------------------------> |  PostgreSQL 16 (hot standby) |
   |                         |                                     |                              |
   |  archive_command:       |   WAL segments over SSH             |  pgBackRest REPOSITORY       |
   |  pgbackrest archive-push| ----------------------------------> |  /pgbackup/pgbackrest        |
   |                         |                                     |  (encrypted, compressed)     |
   |                         |   start/stop backup, WAL switch     |                              |
   |                         | <---------------------------------- |  pgBackRest runs backups     |
   +-------------------------+                                     |  (cron, backup-standby=y)    |
                                                                   +------------------------------+
```

How "backup from standby" works:

* The **data files are read from the standby**, so the backup I/O does not load
  the primary.
* pgBackRest still has to talk to the **primary** for `pg_backup_start`,
  `pg_backup_stop` and a WAL switch. It does that over SSH.
* **WAL archiving is always done by the primary** (`archive_mode = on`,
  not `always`). The standby only reads WAL back (`restore_command`).
* The backup host (the standby) has `pg1` = itself and `pg2` = the primary in
  `pgbackrest.conf`. pgBackRest works out at runtime which one is the primary.

Standalone servers (`pg_standalone`) are shown in section 10.

**Known weakness of this 2-node layout:** the repository sits on the standby.
If you lose that server you lose the backups too. For production, put the
repository on S3-compatible storage or a dedicated repository host
(see section 9).

---

## 2. Requirements

| Item | Detail |
|---|---|
| Targets | 2 x RHEL 9 (or Rocky/Alma/Oracle Linux 9), x86_64 or aarch64 |
| Network | Primary and standby reach each other on TCP 5432 and 22; both reach the PGDG repository (or your own mirror, `pg_use_pgdg_repo: false`) |
| Name resolution | Inventory names must resolve, or set `ansible_host` |
| Controller | ansible-core 2.12 or newer, Python 3 |
| Access | An SSH user with sudo on both targets |
| Time | Keep clocks in sync (chrony); replication and backup timestamps depend on it |
| Disk | Backup host needs space for the repository (`pgbackrest_repo_path`) |

Install the collections once on the controller:

```bash
ansible-galaxy collection install -r requirements.yml
```

The targets need the `python3-psycopg2` package for the PostgreSQL modules; the
playbook installs it. If you use a non-default Ansible Python interpreter on
the targets, make sure psycopg2 is importable by that interpreter.

---

## 3. Project layout

```
pg_ansible/
├── ansible.cfg                  # pipelining (needed for become_user: postgres)
├── inventory.yml                # EDIT: your two hosts
├── requirements.yml             # collections
├── site.yml                     # the playbook, 7 plays (0-6)
├── gen_vault.sh                 # generates + encrypts fresh secrets locally
├── group_vars/postgres/
│   ├── vars.yml                 # EDIT: all non-secret settings
│   └── vault.yml                # secrets (ENCRYPT IT)
├── group_vars/pg_standalone/
│   └── vars.yml                 # stanza name per standalone server
└── roles/
    ├── postgresql/
    │   ├── handlers/main.yml    # restart / reload
    │   ├── tasks/install.yml    # repo, packages, firewall
    │   ├── tasks/configure.yml  # conf.d, TLS cert, pg_hba (shared)
    │   ├── tasks/server.yml     # shared build: initdb, config, start, base roles
    │   ├── tasks/primary.yml    # server.yml + replication role + slots
    │   ├── tasks/standalone.yml # server.yml only (no replication)
    │   ├── tasks/standby.yml    # pg_basebackup, standby.signal
    │   └── templates/           # postgresql_ansible.conf.j2, pg_hba.conf.j2
    └── pgbackrest/
        ├── tasks/configure.yml  # dirs, pgbackrest.conf, logrotate
        ├── tasks/ssh.yml        # key exchange between the nodes
        ├── tasks/stanza.yml     # which stanzas this host manages
        ├── tasks/stanza_one.yml # stanza-create, check, first backup, cron (per stanza)
        ├── tasks/verify.yml     # status report
        └── templates/pgbackrest.conf.j2
```

---

## 4. Configure

1. **Inventory** - edit `inventory.yml`: one host in `pg_primary`, one in
   `pg_standby`, and set `ansible_user`.
2. **Variables** - edit `group_vars/postgres/vars.yml`. At minimum review:
   * `pg_version` (default 16)
   * `pg_cluster_cidr` - the subnet that holds both nodes (used in `pg_hba.conf`)
   * `shared_buffers` and other values in `pg_conf_params`
   * `pgbackrest_repo_path` - a mount with enough space on the standby
   * retention and schedule
3. **Secrets** - the vault file holds five secrets:

   | Variable | Used for |
   |---|---|
   | `vault_postgres_superuser_password` | `postgres` role password |
   | `vault_replication_password` | `replicator` role (streaming replication) |
   | `vault_monitoring_password` | `monitor` role |
   | `vault_pgbackrest_cipher_pass` | encryption of the backup repository |
   | `vault_pgbackrest_s3_key` / `_secret` | only for an S3 repository |

   The `vault.yml` shipped in this folder contains **temporary values that
   were generated in a chat sandbox**. Replace them with your own:

   ```bash
   rm group_vars/postgres/vault.yml
   ./gen_vault.sh            # writes fresh random secrets and encrypts the file
   ```

   Or encrypt the existing file: `ansible-vault encrypt group_vars/postgres/vault.yml`.

   **Back up `vault_pgbackrest_cipher_pass` somewhere separate.** pgBackRest
   cannot change the cipher pass of an existing repository, and without it the
   backups cannot be read.

---

## 5. Run

```bash
ansible-playbook site.yml --ask-vault-pass
# or:  ansible-playbook site.yml --vault-password-file .vault_pass
```

Run one stage at a time (useful for a first test):

```bash
ansible-playbook site.yml --tags preflight,install  --ask-vault-pass
ansible-playbook site.yml --tags primary            --ask-vault-pass
ansible-playbook site.yml --tags standalone         --ask-vault-pass
ansible-playbook site.yml --tags standby            --ask-vault-pass
ansible-playbook site.yml --tags pgbackrest,stanza,verify --ask-vault-pass
```

Tags: `preflight install primary standalone standby pgbackrest stanza verify`.

### What each play does

| # | Play | Hosts | Result |
|---|---|---|---|
| 0 | Pre-flight | all | Checks RHEL 9, exactly one primary, backup host is a standby, vault loaded |
| 1 | Install | all | PGDG repo, `postgresqlNN-server`, contrib, pgBackRest, psycopg2, firewall |
| 2 | Primary | primary | `initdb` (with data checksums), config, TLS cert, start; creates `replicator` and `monitor` roles and a physical replication slot |
| 2b | Standalone | standalone servers | Same build as the primary, but no replication role, no slot, no replication rule in `pg_hba.conf` |
| 3 | Standby | standby | `.pgpass`, `pg_basebackup` (stream, using the slot), `standby.signal`, config, start; asserts `pg_is_in_recovery()` |
| 4 | pgBackRest config | all | Directories, `pgbackrest.conf`, logrotate, ed25519 SSH keys, key exchange, known_hosts, SSH test |
| 5 | Stanza | standby (+ standalone with S3) | For every stanza this host manages: `stanza-create`, `check`, first full backup (if none exists), cron for full and differential |
| 6 | Verify | all | Replication state, archiver counters, `pgbackrest info` |

### How configuration is applied

The distro `postgresql.conf` is not rewritten. The playbook adds
`include_dir = 'conf.d'` and writes all managed settings to
`conf.d/10-ansible.conf`. `pg_hba.conf` is written in full. Changes to the
settings trigger a **restart** handler (some parameters need it), changes to
`pg_hba.conf` a **reload**. Expect a short restart on the first run and
whenever you change restart-only parameters.

---

## 6. Verify manually

```bash
# Primary: is the standby streaming?
sudo -u postgres psql -c "SELECT application_name, state, sync_state, replay_lag FROM pg_stat_replication;"
# Primary: is WAL being archived without failures?
sudo -u postgres psql -c "SELECT archived_count, failed_count, last_archived_wal FROM pg_stat_archiver;"

# Standby: really a standby?
sudo -u postgres psql -c "SELECT pg_is_in_recovery();"      # t

# Standby (backup host): repository and backups
sudo -u postgres pgbackrest --stanza=main info
sudo -u postgres pgbackrest --stanza=main check
```

To prove that backups come from the standby, run a backup with the console log
at `info` and look for the line saying it is backing up from the standby:

```bash
sudo -u postgres pgbackrest --stanza=main --type=diff backup
```

---

## 7. Day-2 operations

### Backups
```bash
sudo -u postgres pgbackrest --stanza=main --type=full backup     # on the standby
sudo -u postgres pgbackrest --stanza=main info
sudo -u postgres pgbackrest --stanza=main --repo=1 verify         # checksum check of the repo
```
Cron jobs live in the `postgres` user's crontab on the standby (`crontab -l -u postgres`).
Logs: `/var/log/pgbackrest/` (rotated daily, 14 kept).

### Restore (point-in-time recovery) on a node
Stop PostgreSQL first, then:
```bash
sudo -u postgres pgbackrest --stanza=main --delta \
     --type=time "--target=2026-12-01 10:30:00+01" --target-action=promote restore
sudo systemctl start postgresql-16
```
`--delta` restores only the files that differ. For a standby rebuilt from the
repository use `--type=standby`. Test restores regularly; an untested backup is a hope, not a backup.

### Rebuild the standby
```bash
# on the standby
sudo systemctl stop postgresql-16
sudo -u postgres rm -rf /var/lib/pgsql/16/data/*      # or: pgbackrest --delta restore --type=standby
ansible-playbook site.yml --tags standby,pgbackrest --ask-vault-pass
```
The standby play only clones when `PG_VERSION` is absent, and only then creates `standby.signal`.

### Rotate passwords
Edit the vault (`ansible-vault edit group_vars/postgres/vault.yml`), then:
```bash
ansible-playbook site.yml --tags primary,standby -e pg_update_passwords=true --ask-vault-pass
```
Without `pg_update_passwords=true` existing role passwords are left alone (SCRAM
hashes cannot be compared, so the modules cannot tell whether they changed).
The standby's `.pgpass` is rewritten on every run. The cipher pass is the exception: **do not rotate it.**

### Failover / switchover (manual)
This project builds the cluster; it does not automate failover (use Patroni or repmgr for that).
Manual promotion of the standby:
```bash
sudo -u postgres /usr/pgsql-16/bin/pg_ctl promote -D /var/lib/pgsql/16/data
```
Afterwards:
* **Do not re-run `site.yml` unchanged.** It assumes the inventory roles are current. Swap the groups
  in `inventory.yml` first (or rebuild the old primary as the new standby).
* With `pgbackrest_backup_standby: "y"` backups fail while no standby exists. Set it to `"prefer"`
  (pgBackRest 2.46+) to fall back to the primary automatically.
* The new primary archives WAL with the same `archive_command`, so the repository stays continuous
  as long as the repository host is reachable.

---

## 8. Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `Failed to set permissions on the temporary files` | `become_user` without pipelining. Keep `pipelining = True` in `ansible.cfg`, or install `acl` on the targets |
| psycopg2 errors in `postgresql_*` tasks | Wrong Python on the target. Install `python3-psycopg2` for the interpreter Ansible uses |
| `pg_basebackup: ... no pg_hba.conf entry ... no encryption` | The `hostssl replication` rule is missing or `pg_cluster_cidr` is wrong; the standby connects with `sslmode=require` |
| `pg_basebackup: directory ... exists but is not empty` | A previous failed attempt left files. Empty the standby data dir and re-run `--tags standby` |
| Standby is up but `pg_stat_replication` is empty on the primary | Check `primary_conninfo` in `conf.d/10-ansible.conf`, the `.pgpass`, and the firewall |
| `ssh: Permission denied (publickey)` in the SSH test | Check sshd `AllowUsers`/`AllowGroups`, and that the `postgres` account is not blocked (a locked password is fine with `UsePAM yes`, a disabled account is not) |
| `stanza-create` fails: "unable to find primary cluster" | Primary not running, `pg2-host` unreachable, or SSH not working from the standby to the primary |
| `check` fails: "WAL segment ... was not archived" | `archive-push` on the primary cannot reach the repo. Run `sudo -u postgres pgbackrest --stanza=main archive-push --log-level-console=debug /path/to/segment` on the primary, and look at `failed_count` in `pg_stat_archiver` |
| `archive-push` works as `postgres` in a shell but fails from PostgreSQL | **SELinux.** See below |
| backup fails: "unable to find standby cluster" | `backup-standby = y` and no standby is reachable. Fix replication or set `"prefer"` |
| Version mismatch errors between nodes | Both nodes need the same pgBackRest version: `pgbackrest version` |

### SELinux
`archive_command` makes the PostgreSQL process (`postgresql_t`) start `ssh`. Depending on the policy version, that may be denied.
Check for denials:
```bash
sudo ausearch -m avc -ts recent | grep -E 'postgresql_t|ssh'
```
Preferred fix: build a small local policy module:
```bash
sudo ausearch -m avc -ts recent | audit2allow -M pgbackrest_ssh
sudo semodule -i pgbackrest_ssh.pp
```
Quick opt-in workaround: `pg_selinux_postgresql_permissive: true` makes only the `postgresql_t` domain permissive. It weakens SELinux for PostgreSQL, so treat it as a stopgap.
A custom `pg_data_dir` needs a matching file context, for example:
```bash
sudo semanage fcontext -a -t postgresql_db_t "/pgdata(/.*)?" && sudo restorecon -Rv /pgdata
```
The repository path may also need a suitable label if you hit denials there.

---

## 9. Hardening and production notes

* **Repository location.** Prefer S3-compatible storage (`pgbackrest_repo_type: s3`, fill in the bucket
  variables and the two S3 vault secrets) or a dedicated repository host. With S3 both nodes write to the
  bucket directly, but the backup host still needs SSH to the primary for backup-from-standby.
* **TLS.** The self-signed certificate (`pg_ssl_selfsigned: true`) gives encryption, not authentication
  (`sslmode=require`). Use certificates from your CA, set `pg_ssl_selfsigned: false`, point
  `ssl_cert_file`/`ssl_key_file` at them, and move to `sslmode=verify-full` in the template.
* **Restart-only parameters.** Changing `wal_level`, `archive_mode`, `max_wal_senders`,
  `shared_buffers` and similar restarts PostgreSQL. Plan a window.
* **WAL protection.** `max_slot_wal_keep_size` stops a dead standby from filling `pg_wal` on the primary,
  at the cost of invalidating the slot if the cap is reached. `archive-push-queue-max` does the same for
  a dead repository (WAL is dropped from the queue, which breaks PITR continuity until the next full backup).
* **Passwords in `.pgpass`.** Avoid `:` and `\` in the replication password (the generated ones are safe).
* **Sudo.** The SSH user needs sudo; the playbook uses `become_user: postgres` for database work.
* **Monitoring.** The `monitor` role has `pg_monitor`. Alert on `pg_stat_archiver.failed_count`,
  replication lag, `pgbackrest info` age of the last backup and free space in the repository.
* **Vault.** Never commit `.vault_pass`. Use separate vault files per environment.
* **Not covered here:** automatic failover, connection pooling, PostgreSQL extensions (pgaudit etc.),
  and more than one standby (extra standbys get built as replicas by play 3, but only the first
  standby is the backup host).

---

## 10. Standalone servers (no standby)

Hosts listed under `pg_standalone` in `inventory.yml` are plain single servers.
The sample inventory has `pgdb03` and `pgdb04`.

```
   pgdb03 (standalone) --- archive-push (WAL, over SSH) ---+
                                                           v
   pgdb04 (standalone) --- archive-push (WAL, over SSH) -> BACKUP HOST (the standby of the pair)
                                                           |  repository: stanzas main, pgdb03, pgdb04
   backups are PULLED by the backup host over SSH  <-------+  cron (staggered) runs all of them
```

### What is different from the pair

| Topic | Standalone server |
|---|---|
| Build | `server.yml` only: `initdb`, config, TLS, monitoring role. No `replicator` role, no slot, no replication rule in `pg_hba.conf` |
| Stanza | One per server, named after the short host name (`pgbackrest_stanza` in `group_vars/pg_standalone/vars.yml`). The pair keeps `main` |
| Backups | Taken from the server itself (there is nothing else to back up from). The backup host starts them over SSH, so the repository stays in one place |
| Repository | Same repository, same cipher pass, same retention as the pair |
| Schedule | Same times as the pair, shifted by `pgbackrest_stagger_minutes` (30) per server so they do not all start together |
| SSH trust | Only standalone <-> backup host. Standalone servers get no access to each other or to the primary |
| High availability | None. If a standalone server dies you restore it from the repository (section 7) |

### Add or remove a standalone server

1. Add the host under `pg_standalone` in `inventory.yml`.
2. Run `ansible-playbook site.yml --ask-vault-pass`, or only the relevant stages:
   `--tags install,standalone,pgbackrest,stanza,verify --limit pgdb05.example.com,pgdb02.example.com`
   (include the backup host in `--limit`, because it has to learn the new stanza).
3. Per-server settings (memory, extra `pg_hba` rules, a different data dir) go in `host_vars/<host>.yml`.

To retire a server: remove it from the inventory, then delete its stanza from the repository on the backup host:
```bash
sudo -u postgres pgbackrest --stanza=pgdb03 --repo=1 stanza-delete --force   # stop PostgreSQL on pgdb03 first; deletes ALL its backups and WAL
```
and remove its section from `/etc/pgbackrest/pgbackrest.conf` (re-running the playbook rewrites that file without it) and its cron lines (`crontab -e -u postgres`).

### Things to watch

* **Load on the backup host.** It now reads the pair's data and pulls every standalone server's backup over
  SSH, stores all of it, and compresses. Size `pgbackrest_repo_path`, CPU (`pgbackrest_process_max`) and network
  for the sum of all databases. Move to S3 or a dedicated repository host as the estate grows.
* **One repository, many stanzas.** A failure of the repository affects all servers. `pgbackrest info` lists every stanza.
* **S3 repository.** With `pgbackrest_repo_type: s3` there is no repository host. Each standalone server then
  runs its own `stanza-create`, backups and cron against the bucket (play 5 runs on it), and needs no SSH access to anything.
* **Stanza names must be unique** (pre-flight checks this). Two hosts with the same short name (`db1.a.example`, `db1.b.example`)
  need an explicit `pgbackrest_stanza` in `host_vars`.
* **Cron times.** Staggering wraps inside the day. With many servers lower `pgbackrest_stagger_minutes` or start earlier
  so the weekday of a late job does not change.
* **Restores for a standalone server** use its stanza: `pgbackrest --stanza=pgdb03 --delta restore` on that server
  (with a posix repository it reads the backup over SSH from the backup host).
* **Version.** All servers must run the same pgBackRest version as the backup host (`pgbackrest version`).
