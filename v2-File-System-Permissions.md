> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[File System Permissions|File-System-Permissions]].

Two accounts use an OWA install: the **web server user** (or PHP-FPM pool user) that runs `index.php`, `log.php` and `api/`, and the **CLI user** whose crontab runs `cli.php cmd=schedule-run`. They can be the same account. When they are not, several paths must be writable by both.

## What each account needs

| Path | Web server user | CLI user | Why |
|---|---|---|---|
| The OWA directory and its code | read | **write**, for [[automatic updates|v2-Automatic-Updates]] | See [OWA's code](#owas-code) |
| `owa-config.php` | read | read | Database credentials and keys. The installer writes it with mode `0750` |
| The directory holding `owa-config.php` | write, while installing | write, for `cmd=reset-secrets` | The installer creates the file. `reset-secrets` writes `owa-config.php.tmp` beside it and renames it over the original |
| `cli.php` | **none** | read | See [cli.php](#cliphp) |
| The data directory, `owa-data/` or `OWA_DATA_DIR` | write | write | Below |
| `owa-data/logs/` and everything under it | write | write | The error log and the file queue |
| `owa-data/ua-parser/` | read | write | `cmd=ua-update-definitions` writes the user-agent patterns |
| `owa-data/maxmind/` or `OWA_MAXMIND_DATA_DIR` | read | write | `cmd=geoip-update-db` and the `refresh-geoip-db` job write the GeoLite2 database |
| `owa-data/updates-<32 hex>/` and `owa-data/updating` | read | write | Automatic updates: the release tarballs downloaded, a failed install, and the install lock. Created by the CLI user, with the modes they need |
| `owa-update.php`, in the OWA directory | read | write | The install marker, while an update is being installed. Written by the CLI user, who can write OWA's code |
| `public/tracker/`, or `tracker/` in `OWA_PUBLIC_PATH` | write | write | The Profiles' tracking bundles |
| The rest of `public/` | read | read | Built scripts, styles and the tracker, written by the build or the release tarball |

On a `collector` (see [[Server Roles|v2-Server-Roles]]), both accounts need `owa-data/logs/`: it holds the file queue that keeps beacons while AWS SQS does not answer, which the CLI user's `drain-tracker-ingest forward_only=1` sends on.

## The data directory

`owa-data/` in the OWA directory, or the directory `OWA_DATA_DIR` names in `owa-config.php`. The installer checks that `owa-data/` exists and that its `logs/` is writable by the web server user. The other subdirectories are created on first use, after installation.

| Under the data directory | Written by | When |
|---|---|---|
| `logs/errors_<hash>.txt` | Both | Any notice or error. The name embeds a hash derived from the install, and changes when `cmd=reset-secrets` replaces the keys. `error_log_file` names another path |
| `logs/events.txt`, `logs/unprocessed/`, `processing/`, `delayed/`, `archive/` and `dead-letter/` | Both | The file queue. `log.php` appends beacons; `drain-tracker-ingest` moves batches through the rest. A beacon whose database write fails is queued here too, so they are used when queueing is off as well. `async_log_dir` names another directory |
| `ua-parser/regexes.php` | CLI | `cmd=ua-update-definitions` |
| `maxmind/<edition>.mmdb` | CLI | `cmd=geoip-update-db`, while the MaxMind GeoIP module is active |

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

OWA creates the error log and the queue's `events.txt` with mode `0664`, and the directories both accounts write with mode `0775`, whatever the umask: the file queue's directories, `public/tracker/`, `ua-parser/` and `maxmind/`, and any missing parent of them. A file or directory created by either account is writable by the other **only through its group**. Where the accounts differ, a link one of them puts at the name of the error log or of a file queue's file is never written through by the other: the write fails, and the line is left out of the file. Directories are made with their mode as they are created, never changed after.

1. Put both accounts in one group, such as the web server's.
2. Create the directories before the first request and the first cron run, with the shared group and the setgid bit:

   ```bash
   cd /path/to/owa
   mkdir -p owa-data/logs/{unprocessed,processing,delayed,archive} \
            owa-data/logs/dead-letter/{unprocessed,processing,delayed,archive} \
            owa-data/ua-parser owa-data/maxmind public/tracker
   chgrp -R www-data owa-data public/tracker
   chmod -R g+rwX owa-data public/tracker
   find owa-data public/tracker -type d -exec chmod g+s {} +
   ```

   Use your web server's group in place of `www-data`. The setgid bit makes new files take the directory's group.
3. Run `php cli.php cmd=instance-info` as the CLI user.

Running the cron entry as the web server user avoids this, at the cost of giving that account `cli.php` and, for automatic updates, write access to OWA's code.

## cli.php

`cli.php` runs every command as an administrator, with no sign-in: anyone who can run it has full control of the install, including its users and data. Make it readable only by the CLI user:

```bash
chmod 0700 cli.php
```

Requested over HTTP, `cli.php` answers **404** and runs nothing.

## Keeping files off the web

The `.htaccess` in the OWA directory denies every request except `index.php`, `log.php`, `install.php`, `blank.php`, `api/` and `public/`. It takes effect only on Apache with `AllowOverride All` for the OWA directory. On nginx or any server that does not read `.htaccess`, do the same in the server configuration: serve only those, and deny everything else in the OWA directory. A list of what to deny falls behind: `owa-config.php`, `cli.php` and `owa-data/` are the obvious ones, and a release can add more. The top-level files OWA writes for itself, `release.php` (the release's version and requirements) and `owa-update.php` (the install marker), are PHP files that exit at once, so a request for either shows nothing on any server. `OWA_DATA_DIR` outside the document root keeps the data directory off the web whatever the server.

On a shared server, make `owa-config.php` unreadable by other accounts: `0750`, or `0640`, with the web server's group.

## Related

- [[Server Roles|v2-Server-Roles]]: which server writes which queue
- [[Data Retention|v2-Data-Retention]]: what the archive directories keep, and for how long
- [[MaxMind GeoIP|v2-MaxMind-GeoIP]]: the GeoLite2 database directory
