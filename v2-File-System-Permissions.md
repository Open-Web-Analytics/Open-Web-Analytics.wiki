> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[File System Permissions|File-System-Permissions]].

Two accounts use an OWA install: the **web server user** (or PHP-FPM pool user) that runs `index.php`, `log.php` and `api/`, and the **CLI user** whose crontab runs `cli.php cmd=schedule-run`. They can be the same account. When they are not, two paths must be writable by both: `owa-data/logs/` and `public/tracker/`.

## What each account needs

| Path | Web server user | CLI user | Why |
|---|---|---|---|
| The OWA directory and its code | read | **write**, for [[automatic updates|v2-Automatic-Updates]] | See [OWA's code](#owas-code) |
| `owa-config.php` | read | read | Database credentials and keys. The installer writes it with mode `0750` |
| The directory holding `owa-config.php` | write, while installing | write, for `cmd=reset-secrets` | The installer creates the file. `reset-secrets` writes `owa-config.php.tmp` beside it and renames it over the original |
| `cli.php` | **none** | read | See [cli.php](#cliphp) |
| The data directory, `owa-data/` or `OWA_DATA_DIR` | read | **write, and no other account** | Below. OWA runs the overrides in its `conf/` only when nobody else can write it |
| `owa-data/logs/` and everything under it | write | write | The error log, and the file queue's inbox, `incoming-tracking-events/` |
| `owa-data/queue/`, or `OWA_ASYNC_LOG_DIR` | read | **write, and no other account** | The file queue: its batches, archive and dead letters |
| `owa-data/conf/` | read | **write, and no other account** | Overrides of `conf/` files, and the user-agent patterns `cmd=ua-update-definitions` writes to `conf/ua-parser/` |
| `owa-data/maxmind/` or `OWA_MAXMIND_DATA_DIR` | read | write | `cmd=geoip-update-db` and the `refresh-geoip-db` job write the GeoLite2 database |
| `owa-data/updates-<32 hex>/` | read | write | Automatic updates: the release tarballs downloaded, and a failed install. Created by the CLI user, with the modes they need |
| `owa-update.php` and `owa-update-lock.php`, in the OWA directory | read | write | The install marker, while an update is being installed, and the install lock. Written by the CLI user, who can write OWA's code |
| `public/tracker/`, or `tracker/` in `OWA_PUBLIC_PATH` | write | write | The Profiles' tracking bundles |
| The rest of `public/` | read | read | Built scripts, styles and the tracker, written by the build or the release tarball |

On a `collector` (see [[Server Roles|v2-Server-Roles]]), both accounts need `owa-data/logs/`: `log.php` keeps beacons in the inbox there while AWS SQS does not answer, and the CLI user's `drain-tracker-ingest forward_only=1` copies them into the file queue and sends them on.

## The data directory

`owa-data/` in the OWA directory, or the directory `OWA_DATA_DIR` names in `owa-config.php`. The installer checks that `owa-data/` exists and that its `logs/` is writable by the web server user. The other subdirectories are created on first use, after installation. `logs/` is the only one the web server writes.

| Under the data directory | Written by | When |
|---|---|---|
| `logs/errors_<hash>.txt` | Both | Any notice or error. The name embeds a hash derived from the install, and changes when `cmd=reset-secrets` replaces the keys. `error_log_file` names another path |
| `logs/incoming-tracking-events/` | Both | The file queue's inbox. `log.php` writes beacons to `events_<hash>.txt`, and a beacon to retry later to `delayed_<due>_<hash>.txt`, under the install's hash. `drain-tracker-ingest` copies each file into `queue/` and removes it, and takes no other name. A beacon whose database write fails is queued here too, so it is used when queueing is off as well. With `async_log_dir` set, the inbox is `incoming-tracking-events/` in that directory |
| `queue/`: `unprocessed/`, `processing/`, `delayed/`, `archive/` and `dead-letter/` | CLI | The file queue, which only `drain-tracker-ingest` writes. A link at any of its directories is refused. `async_log_dir` names another directory |
| `conf/` | An administrator, as the CLI user | Overrides of the shipped `conf/` files: `channels.php`, which replaces the shipped rules, and `searchengines.php`, `socialnetworks.php`, `aiassistants.php`, `videosites.php`, `shoppingsites.php`, `beacon_compat.php` and `cube_columns.php`, each merged into the shipped list. See [[Channels and Attribution\|v2-Channels-and-Attribution]] and [[Filters\|v2-Filters#configuration-lists]] |
| `conf/ua-parser/regexes.php` | CLI | `cmd=ua-update-definitions` |
| `maxmind/<edition>.mmdb` | CLI | `cmd=geoip-update-db`, while the MaxMind GeoIP module is active |

The files in `conf/` are PHP, which the CLI user runs. OWA runs one only when the file, `conf/` and the data directory each belong to the owner of OWA's files (the owner of `owa.php`) or to root, and **none is writable by group or others**. A link below the data directory is refused; the data directory itself may be a link. Otherwise OWA uses the shipped file, and **System health** shows an **Overrides** finding naming the file and why. The same rule applies to `regexes.php` in `ua_regexes_dir` when that is set. Overrides in the data directory itself, beside `conf/`, are not read, and the same finding names them.

`cmd=instance-info` and the installer's environment check report the data directory and log directory as writable or not. `instance-info` also checks the error log.

## OWA's code

The cron user installs updates, so it must be able to write every file and directory of OWA's code. The web server user must not.

| | |
|---|---|
| Owner | The cron user |
| Directories | `0755` |
| Files | `0644`, and `cli.php` `0700` |

Group write is fine while the web server user is not in the files' group, for example where several trusted accounts upload the files by FTP. Where PHP runs as the account that owns the files (suexec, or a PHP-FPM pool per account), the web server user and the cron user are one account, and nothing more can be tightened.

OWA never changes these modes. An automatic update keeps the mode of every file it replaces, and new files take the release package's.

The **System health** screen warns when the web server user can write the OWA directory, `owa.php`, `Core/` or `modules/` and does not own it: whatever compromises PHP could then change OWA's code.

## When the two accounts differ

OWA creates the error log and the inbox's files with mode `0664`, and the directories both accounts write with mode `0775`, whatever the umask: the inbox and `public/tracker/`, and any missing parent of them. It creates the file queue's directories, `conf/ua-parser/` and `maxmind/`, which only the CLI user writes, with mode `0755`. A file or directory created by either account is writable by the other **only through its group**. Where the accounts differ, a link one of them puts at the name of the error log or of a file queue's file is never written through by the other: the write fails, and the line is left out of the file. Directories are made with their mode as they are created, never changed after.

1. Put both accounts in one group, such as the web server's.
2. Create the directories before the first request and the first cron run. The data directory, `conf/` and `queue/` belong to the CLI user and are writable by it only; `logs/` and `public/tracker/` take the shared group and the setgid bit:

   ```bash
   cd /path/to/owa
   mkdir -p owa-data/conf owa-data/queue \
            owa-data/logs/incoming-tracking-events \
            public/tracker
   chmod go-w owa-data owa-data/conf owa-data/queue
   chgrp -R www-data owa-data/logs public/tracker
   chmod -R g+rwX owa-data/logs public/tracker
   find owa-data/logs public/tracker -type d -exec chmod g+s {} +
   ```

   Use your web server's group in place of `www-data`. The setgid bit makes new files take the directory's group.
3. Run `php cli.php cmd=instance-info` as the CLI user.

`cmd=install`, run as the CLI user, removes group and other write from the data directory, `conf/` and `queue/`, and gives `logs/` and its inbox the web server's group (`web-group=<group>`, else the OWA directory's group), group write and the setgid bit. It changes only directories that user owns, and prints what it changed or could not. An update changes none of these modes.

Running the cron entry as the web server user avoids this, at the cost of giving that account `cli.php` and, for automatic updates, write access to OWA's code.

## cli.php

`cli.php` runs every command as an administrator, with no sign-in: anyone who can run it has full control of the install, including its users and data. Make it readable only by the CLI user:

```bash
chmod 0700 cli.php
```

Requested over HTTP, `cli.php` answers **404** and runs nothing. Run as root, it refuses unless given `--allow-root`: run it as the CLI user. See [[Command Line Interface|v2-Command-Line-Interface#how-a-command-runs]].

## Keeping files off the web

The `.htaccess` in the OWA directory denies every request except `index.php`, `log.php`, `install.php`, `blank.php`, `api/` and `public/`. It takes effect only on Apache with `AllowOverride All` for the OWA directory. On nginx or any server that does not read `.htaccess`, do the same in the server configuration: serve only those, and deny everything else in the OWA directory. A list of what to deny falls behind: `owa-config.php`, `cli.php` and `owa-data/` are the obvious ones, and a release can add more. The top-level files OWA writes for itself, `release.php` (the release's version and requirements), `owa-update.php` (the install marker) and `owa-update-lock.php` (the install lock), are PHP files that exit at once, so a request for any of them shows nothing on any server. `OWA_DATA_DIR` outside the document root keeps the data directory off the web whatever the server.

On a shared server, make `owa-config.php` unreadable by other accounts: `0750`, or `0640`, with the web server's group.

## Related

- [[Server Roles|v2-Server-Roles]]: which server writes which queue
- [[Data Retention|v2-Data-Retention]]: what the archive directories keep, and for how long
- [[MaxMind GeoIP|v2-MaxMind-GeoIP]]: the GeoLite2 database directory
