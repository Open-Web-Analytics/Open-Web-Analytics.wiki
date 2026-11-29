> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[File System Permissions|File-System-Permissions]].

Two accounts use an OWA install: the **web server user** (or PHP-FPM pool user) that runs `index.php`, `log.php` and `api/`, and the **CLI user** whose crontab runs `cli.php cmd=schedule-run`. They can be the same account. When they are not, one path must be writable by both: `owa-data/logs/`.

## What each account needs

| Path | Web server user | CLI user | Why |
|---|---|---|---|
| The OWA directory and its code | read | **write**, for [[automatic updates|v2-Automatic-Updates]] | See [OWA's code](#owas-code) |
| `owa-config.php` | read | read | Database credentials and keys. The installer writes it with mode `0750` |
| The directory holding `owa-config.php` | write, while installing | write, for `cmd=reset-secrets`, `cmd=core-install` on a new installation, and the upgrade's update 106 | The installer creates the file. The commands write a temporary file beside it, `.owa-config.php.<random>.tmp`, and rename it over the original; `core-install` and update 106 only when the file has no `OWA_SECRET` |
| `cli.php` | **none** | read | See [cli.php](#cliphp) |
| The data directory, `owa-data/` or `OWA_DATA_DIR` | read | **write, and no other account** | Below. OWA runs the overrides in its `conf/` only when nobody else can write it |
| `owa-data/logs/` and everything under it | write | write | The error log, and the file queue's inbox, `incoming-tracking-events/` |
| `owa-data/queue/`, or `OWA_ASYNC_LOG_DIR` | read | **write, and no other account** | The file queue: its batches, archive and dead letters |
| `owa-data/conf/` | read | **write, and no other account** | Overrides of `conf/` files, and the user-agent patterns `cmd=ua-update-definitions` writes to `conf/ua-parser/` |
| `owa-data/maxmind/` or `OWA_MAXMIND_DATA_DIR` | read | write | `cmd=geoip-update-db` and the `refresh-geoip-db` job write the GeoLite2 database |
| `owa-data/updates-<32 hex>/` | read | write | Automatic updates: the release tarballs downloaded, and a failed install. Created by the CLI user, with the modes they need |
| `owa-update.php` and `owa-update-lock.php`, in the OWA directory | read | write | The install marker, while an update is being installed, and the install lock. Written by the CLI user, who can write OWA's code |
| `public/tracker/`, or `tracker/` in `OWA_PUBLIC_PATH` | read | **write, and no other account** | The Profiles' tracking bundles. Only `cmd=publish-trackers` writes them: a save on the admin screens queues it, and the scheduler runs it |
| The rest of `public/` | read | read | Built scripts, styles and the tracker, written by the build or the release tarball |

On a `collector` (see [[Server Roles|v2-Server-Roles]]), both accounts need `owa-data/logs/`. `log.php` keeps beacons in the inbox there while AWS SQS does not answer. The CLI user's `drain-tracker-ingest forward_only=1` copies them into the file queue and sends them on.

## The data directory

`owa-data/` in the OWA directory, or the directory `OWA_DATA_DIR` names in `owa-config.php`. The installer checks that `owa-data/` exists and that its `logs/` is writable by the web server user. The other subdirectories are created on first use, after installation. `logs/` is the only one the web server writes.

| Under the data directory | Written by | When |
|---|---|---|
| `logs/errors_<hash>.txt` | Both | Any notice or error. The name embeds a hash of `OWA_SECRET`, so a change to it starts a new file. **System health** names the earlier files (**Earlier error logs**). `error_log_file` names another path |
| `logs/incoming-tracking-events/` | Both | The file queue's inbox. `log.php` writes beacons to `events_<hash>.txt`, and a beacon to retry later to `delayed_<due>_<hash>.txt`, under the install's hash. `drain-tracker-ingest` copies each such file into `queue/` and removes it, including files written under an earlier hash, and ignores files with other names. A beacon whose database write fails is queued here too, also when queueing is off. With `async_log_dir` set, the inbox is `incoming-tracking-events/` in that directory |
| `queue/`: `unprocessed/`, `processing/`, `delayed/`, `archive/` and `dead-letter/` | CLI | The file queue, which only `drain-tracker-ingest` writes. A link at any of its directories is refused. `async_log_dir` names another directory |
| `conf/` | An administrator, as the CLI user | Overrides of the shipped `conf/` files: `channels.php`, which replaces the shipped rules, and `searchengines.php`, `socialnetworks.php`, `aiassistants.php`, `videosites.php`, `shoppingsites.php`, `beacon_compat.php` and `cube_columns.php`, each merged into the shipped list. See [[Channels and Attribution\|v2-Channels-and-Attribution]] and [[Filters\|v2-Filters#configuration-lists]] |
| `conf/ua-parser/regexes.php` | CLI | `cmd=ua-update-definitions` |
| `maxmind/<edition>.mmdb` | CLI | `cmd=geoip-update-db`, while the MaxMind GeoIP module is active |

The files in `conf/` are PHP, which the CLI user runs. OWA runs one only when the file, `conf/` and the data directory each belong to the owner of OWA's files (the owner of `owa.php`) or to root, and **none is writable by group or others**. A link below the data directory is refused; the data directory itself may be a link. Otherwise OWA uses the shipped file, and **System health** shows an **Overrides** finding naming the file and why. The same rule applies to `regexes.php` in `ua_regexes_dir` when that is set. Overrides in the data directory itself, beside `conf/`, are not read, and the same finding names them.

`cmd=instance-info` and the installer's environment check report the data directory and log directory as writable or not. `instance-info` also checks the error log.

## OWA's code

The CLI user must be able to write every file and directory of OWA's code, for automatic updates. The web server user must not.

| | |
|---|---|
| Owner | The CLI user |
| Directories | `0755` |
| Files | `0644`, and `cli.php` `0700` |

Files and directories can be group-writable when the web server user is not in their group, for example where several trusted accounts upload the files by FTP. Where PHP runs as the account that owns the files (suexec, or a PHP-FPM pool per account), the web server user and the CLI user are one account.

OWA never changes these modes. An automatic update keeps the mode of every file it replaces, and new files take the release package's.

Third-party modules in `extensions/` take the same owner and modes. An automatic update never writes there; install and update them yourself, as the CLI user.

The **System health** screen warns when the web server user can write the OWA directory, `owa.php`, `Core/`, `modules/` or `extensions/` and does not own it.

## When the two accounts differ

Whatever the umask, OWA creates the error log and the inbox's files with mode `0664`, and the directories both accounts write (the inbox and any missing parent of it) with mode `0775`. It creates the directories only the CLI user writes (the file queue's, `conf/ua-parser/`, `maxmind/` and `public/tracker/`) with mode `0755`. It sets a directory's mode when it creates it, and never changes it afterwards. A file or directory created by either account is writable by the other **only through its group**. Neither account writes through a link the other has put in place of the error log or a file queue file: the write fails, and that line is missing from the file.

1. Put both accounts in one group, such as the web server's.
2. Create the directories before the first request and the first cron run. The data directory, `conf/`, `queue/` and `public/tracker/` belong to the CLI user and are writable by it only; `logs/` takes the shared group and the setgid bit:

   ```bash
   cd /path/to/owa
   mkdir -p owa-data/conf owa-data/queue \
            owa-data/logs/incoming-tracking-events \
            public/tracker
   chmod go-w owa-data owa-data/conf owa-data/queue public/tracker
   chgrp -R www-data owa-data/logs
   chmod -R g+rwX owa-data/logs
   find owa-data/logs -type d -exec chmod g+s {} +
   ```

   Use your web server's group in place of `www-data`. The setgid bit makes new files take the directory's group.
3. Run `php cli.php cmd=instance-info` as the CLI user.

`cmd=core-install`, run as the CLI user, removes group and other write from the data directory, `conf/`, `queue/` and `public/tracker/`, and gives `logs/` and its inbox the web server's group (`web-group=<group>`, else the OWA directory's group), group write and the setgid bit. It changes only directories that user owns, and prints what it changed or could not. It does this at a new installation, and again whenever it is run on an installed system without `--version` or `--file`: `php cli.php cmd=core-install web-group=www-data` puts the modes back. Installing a release changes none of them.

Running the cron entry as the web server user avoids these steps, but gives that account `cli.php` and, for automatic updates, write access to OWA's code.

## cli.php

`cli.php` runs every command as an administrator, with no sign-in. Anyone who can run it has full control of the install, including its users and data. Make it readable only by the CLI user:

```bash
chmod 0700 cli.php
```

Requested over HTTP, `cli.php` answers **404** and runs nothing. Run as root, it refuses unless given `--allow-root`: run it as the CLI user. See [[Command Line Interface|v2-Command-Line-Interface#how-a-command-runs]].

## Keeping files off the web

The `.htaccess` in the OWA directory denies every request except `index.php`, `log.php`, `install.php`, `blank.php`, `api/` and `public/`. It takes effect only on Apache with `AllowOverride All` for the OWA directory. On nginx or any server that does not read `.htaccess`, do the same in the server configuration: serve only those, and deny everything else in the OWA directory. Do not rely on a list of paths to deny. A release can add files. `owa-config.php`, `cli.php` and `owa-data/` are the most important. The top-level files OWA writes for itself, `release.php` (the release's version and requirements), `owa-update.php` (the install marker) and `owa-update-lock.php` (the install lock), are PHP files that exit at once. A request for any of them shows nothing, on any server. With `OWA_DATA_DIR` outside the document root, the data directory is off the web whatever the server.

On a shared server, make `owa-config.php` unreadable by other accounts: `0750`, or `0640`, with the web server's group.

## Related

- [[Server Roles|v2-Server-Roles]]: which server writes which queue
- [[Data Retention|v2-Data-Retention]]: what the archive directories keep, and for how long
- [[MaxMind GeoIP|v2-MaxMind-GeoIP]]: the GeoLite2 database directory
