> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. 1.x does not update itself.

OWA downloads and installs its own patch and minor releases. The scheduler's cron entry does the work, as the user it runs as; the web server never writes OWA's code. A major release is never installed automatically: it is announced in the bell, and you install it as on [[Updating|v2-Updating]].

The **Updates** screen (**Settings → Server configuration → Updates**) shows what automatic updates will do, and holds their settings. `php cli.php cmd=core-update-status` prints the same.

## What it needs

| | |
|---|---|
| A release package | OWA installed from `owa_<version>_packaged.tar`. An OWA directory inside a version control checkout (a `.git`, `.svn`, `.hg` or `.bzr` in it or any directory above it) is never updated automatically: update it with that |
| The cron entry | `cli.php cmd=schedule-run` every minute, as on [[Scheduled Jobs|v2-Scheduled-Jobs]] |
| The cron user can write OWA's code | Every directory of it, since each file is written beside its target and renamed over it, and room on the disk for the release and a backup of the files it replaces. See [[File System Permissions|v2-File-System-Permissions#owas-code]] |
| Plain values in `owa-config.php` | The installer reads `owa-config.php` before OWA loads. A config file that uses `$this` or names an `OWA\` class cannot be read then, so the installation never installs itself |
| A `full` server | Only a server whose [[role|v2-Server-Roles]] is `full` updates itself. Update the others by hand |
| The release's requirements | PHP, its extensions, the database server and the constants the release needs, as the CLI sees them |

`cmd=core-update-status` says which of these is missing. A staged release that cannot be installed here is also a notice in the bell, e-mailed to the admins, naming what to fix; it is checked again every six hours.

## Settings

<!-- BEGIN GENERATED: settings-auto_update -->

**Automatic Updates**

| Setting | Constant | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|---|
| `auto_update` | `OWA_AUTO_UPDATE` | `true` | boolean | install | database | **Install Updates Automatically** — Whether OWA downloads and installs its own patch and minor releases. Never on a version control checkout, and never a major release. |
| `auto_update_level` | `OWA_AUTO_UPDATE_LEVEL` | `minor` | select; one of `Patch and minor releases`, `Patch releases only` | install | database | **Releases To Install** — Patch releases fix bugs and security problems; minor releases also add features. |
| `auto_update_patch_immediately` | `OWA_AUTO_UPDATE_PATCH_IMMEDIATELY` | `true` | boolean | install | database | **Install Patches At Once** — Whether a patch release installs as soon as it is downloaded, rather than in the update window. |
| `auto_update_days` | `OWA_AUTO_UPDATE_DAYS` | (empty) | text; Update Days is a list of days such as sat,sun: mon, tue, wed, thu, fri, sat or sun, separated by commas. | install | database | **Update Days** — The days an update may start on, such as sat,sun. Empty: any day. |
| `auto_update_window` | `OWA_AUTO_UPDATE_WINDOW` | `02:00-06:00` | text; Update Window is two times, HH:MM-HH:MM, such as 02:00-06:00. | install | database | **Update Window** — The time an update may start in, such as 02:00-06:00, in this installation's timezone. Empty: any time. |
| `auto_update_email_success` | `OWA_AUTO_UPDATE_EMAIL_SUCCESS` | `true` | boolean | install | database | **E-mail When An Update Installs** — Whether the admins are e-mailed when an update installs. A failed update is always e-mailed. |
| `admin_notice_email` | `OWA_ADMIN_NOTICE_EMAIL` | (empty) | text; Admin Notice E-mail Address is an e-mail address, or several separated by commas. | install | database | **Admin Notice E-mail Address** — Where notices for OWA's administrators are e-mailed, such as an update that installed or failed. Separate several with commas. Empty sends them to every admin user's address. |

<!-- END GENERATED: settings-auto_update -->

`auto_update_releases_url` (`OWA_AUTO_UPDATE_RELEASES_URL`) names the releases listing, in GitHub's format. It can be set only in `owa-config.php`, so a web admin cannot point the download elsewhere.

| The settings say | An update starts |
|---|---|
| A patch release, **Install Patches At Once** on | At the next scheduler run after it is staged |
| A window, such as `02:00-06:00` | At the first scheduler run inside it, on one of the **Update Days**, in the installation's timezone. A window that crosses midnight, such as `22:00-02:00`, belongs to the day it starts on |
| No window | At the next scheduler run, on any day. The days are not used without a window |

The window bounds when an install may **start**. One that starts at 05:59 runs to the end.

A change takes effect at the next release check, within six hours, or at once with **Check now**.

### What the release check sends

The default listing is `https://updates.openwebanalytics.com/releases`, OWA's update host, which redirects to GitHub's releases API. The request adds `from=<installed version>`, and the host's access logs count installations and their versions from it. Nothing else about the installation is sent: no site URL, no installation id. The request is made every six hours with automatic updates on or off, because it also feeds the bell's release notifications. The tarball, its signature and `SHA256SUMS` are downloaded from the addresses the listing gives, on GitHub.

## How an update happens

### 1. The release check

The `core-update-check` job runs every six hours. It reads the GitHub releases listing once, stores any new release in the bell (see [[Notifications|v2-Notifications]]), then chooses the release to update to: the highest version that is newer than the installed one, in the same major version, not a draft or pre-release, a step **Releases To Install** allows, and shipping `owa_<version>_packaged.tar`.

It downloads that tarball, checks it against the SHA-256 GitHub gives for it, checks its signature (see [Release signatures](#release-signatures)), unpacks it, and checks it can be installed here (the table above). The release is then **staged**, and the admins are told when it will install. A release with an update that must be installed by hand is staged but never installs itself: see [Installing by hand](#installing-by-hand).

A download that fails leaves things as they were, and the next check tries again. The first failure is a notice in the bell; a week of failures is e-mailed. When GitHub cannot be reached, nothing else changes.

One release is staged at a time. A newer one replaces it. When the settings no longer choose it (patch releases only, and a minor is staged), or automatic updates are turned off, it is deleted.

### 2. The start

Every `cli.php` run checks, before OWA loads, whether an install is due. The scheduler's run every minute is the one that normally starts it, so an install starts within a minute of its window opening.

### 3. The copy

The installer takes the install lock, then:

1. Backs up every file it will replace or delete.
2. Copies the release over the OWA directory, `cli.php` last.
3. Deletes OWA's files the release does not ship.
4. Checks every file against the staged release.

A copy that fails, or a new release that does not start, is undone from the backup, and the old release goes on running. Nothing is undone once the new release has started.

### 4. The finish

The new release starts in the same process and runs `cmd=core-update-schema` (its schema updates) and `cmd=publish-trackers`. The admins are told it installed, by e-mail too while **E-mail When An Update Installs** is on. It then runs a release check of its own as a test: if that fails in OWA's code, the admins are told it may not install the release that fixes it. Last, it deletes the staged release and the backup.

### What is kept

The copy never touches:

- `owa-config.php`
- `owa-data/`, and the directory `OWA_DATA_DIR` names
- the tracking bundles, `public/tracker/` or `tracker/` under `OWA_PUBLIC_PATH`
- a module directory that is not OWA's own, such as one you added

OWA's own modules that releases no longer ship (`FileCache`, `Hello`, `MemcachedCache`, `RemoteQueue`) are deleted.

#### File modes

A file that is replaced keeps its mode; a file that is new takes the tarball's. OWA never changes the modes of your files. The cron user must be able to write every directory of OWA's code: each file is written beside its target and renamed over it. See [[File System Permissions|v2-File-System-Permissions#owas-code]].

**The database is not backed up.** Back it up yourself, or with `php cli.php cmd=backup` (see [[Command Line Interface|v2-Command-Line-Interface#backup]]).

## Release signatures

Every release is signed. The Release Packager signs each tarball with an Ed25519 key that only an approved packaging run can use, and publishes the signature beside it as `owa_<version>_packaged.tar.sig`. The release check verifies it against the public keys built into the installed release. A release that is not signed, or not signed by one of those keys, is never staged.

| | |
|---|---|
| What is signed | A statement naming the version, the tarball and its SHA-256, so one release's signature cannot be offered for another |
| The keys | Two, in `Classes\AutoUpdate\Signature::TRUSTED`: the one releases are signed with and a spare kept offline. A key is retired by a release that no longer lists it |
| Needs | PHP's `sodium` extension in the CLI, which PHP bundles |
| When | At the download, before anything is unpacked. `core-update-stage` checks it the same way |

The SHA-256 says the download is the file the listing names. The signature says OWA's maintainers released it, so the check does not depend on where the listing or the tarball came from.

## While an install runs

It usually takes a minute or two.

| | |
|---|---|
| Admin and report screens | HTTP 503, "OWA is updating. This takes a minute or two.", with `Retry-After: 60` |
| REST API | HTTP 503, error code `busy` |
| Tracking, while files are copied | `log.php` answers as usual and drops the beacon |
| Tracking, once the files are copied | Beacons are queued, and ingested once the schema updates are applied |
| `cli.php cmd=schedule-run` | Does nothing, and exits 0 |
| Any other `cli.php` command | Refused: "OWA is installing an update; try again in a minute.", exit code 75 |

The lock is the file `owa-data/updating` (in the data directory). It exists only while an install runs, or while the release check is writing the staged release, and holds one line naming who holds it, its process id and when it started.

## Failures and recovery

`php cli.php cmd=core-update-status` shows the state at any time: what is staged, why it does or does not install, and an unfinished install with its attempts, next retry and last error. The **Updates** screen shows the same. Every notice below is also in the bell; see [[Notifications|v2-Notifications#automatic-update-notices]] for which are e-mailed.

### Before anything is installed

The release check changes nothing on the OWA directory, so nothing here needs undoing.

| Case | What OWA does | What you do |
|---|---|---|
| GitHub cannot be reached, or rate-limits the request | Nothing changes. The next check, six hours later, tries again | Nothing, unless it lasts. `php cli.php cmd=core-update-check` shows the error |
| The download fails, or its SHA-256 does not match GitHub's | Nothing is staged. A notice the first time; an e-mail once it has failed for a week. Tried again every six hours | Check the server can reach `updates.openwebanalytics.com` and GitHub over HTTPS, and that the data directory has room |
| The release is not signed, or not by a key the installation trusts, or the CLI's PHP has no `sodium` extension | Nothing is staged. The same notices as a failed download, naming the reason | A release without a valid signature is not one to install. If it is OWA's, report it. For `sodium`, install or enable PHP's sodium extension for the CLI |
| The release's asset was replaced on GitHub | The staged copy is deleted and the new one downloaded | Nothing |
| A requirement is not met: PHP, an extension, the database server, a constant, the `posix` extension in the CLI | Staged, but does not install itself. A notice and an e-mail naming each problem. Checked again every six hours, and installed once they are fixed | Fix what it names |
| The cron user cannot write a directory the release writes in, or a disk is short of room (the OWA directory's needs the release's size, the data directory's as much again for the backup) | The same, naming one directory or the disk | Fix the ownership or modes (see [File modes](#file-modes)), or free space |
| The staged release is not owned by the cron user, or others can write it | The same | Usually `cli.php` was run as another user, such as root. Delete `owa-data/updates-*/` and run `php cli.php cmd=core-update-check` as the cron user |
| `owa-config.php` uses `$this` or names an `OWA\` class | The same | Use plain values in `owa-config.php` (see [[Configuration\|v2-Configuration]]) |
| The release, or the installed one, has no `updater.php` | The same | Install it by hand, as on [[Updating\|v2-Updating]]. Releases before 2.0 have none |
| An update in the release must be installed by hand | Staged, never installed automatically. A notice and an e-mail naming the update and the backup to take | Take the backup, then `php cli.php cmd=core-update-install` |
| More than one `updates-*` directory in the data directory | Nothing is staged or installed | Delete the ones the cron user does not own. With no unfinished install, deleting all of them is safe too: the next check makes a new one |
| A major release | Announced in the bell only | Install it by hand, as on [[Updating\|v2-Updating]] |

### During the copy

Until every file is the new release's, a failure is undone: every file the copy replaced or deleted is put back from `backup/`, and the old release goes on running.

| Case | What OWA does | What you do |
|---|---|---|
| A file cannot be written or deleted (a directory the cron user cannot write, a full disk) | Undone. Tried again after 1, 3, 10 and 15 minutes, 2 hours and a day, then weekly. A notice at the first failure, a critical one when the retries become weekly, and a reminder at each weekly attempt | Fix the cause the notice names, then `php cli.php cmd=core-update-install` to try at once |
| A file does not match the release after the copy | The same | The same. Something else is writing OWA's files: find what |
| The new release fails before it starts (a fatal error loading it) | Undone, and retried on the same schedule. The old release raises the notice at the next `cli.php` run | Report it; the next release fixes it, and replaces this one |
| The process is killed, or the server restarts | The lock is left. The first `cli.php` run after the attempt's retry time (a minute, after a first attempt) takes it over and starts the attempt again, which carries the copy on. Files already copied are skipped | Nothing, or `php cli.php cmd=core-update-install` not to wait |
| The install runs for 24 hours | Stopped, and counted as a failed attempt | Find what it was waiting on, often the database |
| Putting a file back fails | The notice says how many could not be put back, and names one. The old and new release's files are mixed, so neither may run. Tried again on the same schedule | Run `php cli.php cmd=core-update-install` as the cron user. If that cannot run, copy the originals back by hand: `cp -a owa-data/updates-*/backup/. /path/to/owa/`, as the cron user |
| The staged release is deleted while an install of it is unfinished | Undone. The next release check stages it again, and it installs again | Nothing |

### After the new release has started

From here nothing is undone: the schema updates may already have run, and the old release cannot read the new schema.

| Case | What OWA does | What you do |
|---|---|---|
| A schema update fails | The new release's files stay. The install, its schema updates with it, is tried again on the same schedule, with the same notices. Meanwhile admin screens open the updater, beacons are queued, and no scheduled job runs but `core-update-check`, so reports wait | Fix the cause the notice names, then `php cli.php cmd=core-update-install`. A newer release still installs, and replaces this attempt |
| Republishing the tracking bundles fails | It counts as installed. The "installed" notice says so | `php cli.php cmd=publish-trackers` |
| The new release cannot run its own release check | A critical notice: it may not install the release that fixes it | Install the next release by hand |

### The lock

| Case | What OWA does | What you do |
|---|---|---|
| The process holding the lock died | The next `cli.php` run takes the lock over. Where `flock()` does not work, it waits until the lock file is 10 minutes old | Nothing |
| The lock has not moved for over two hours, and its process is alive | The 503 page and the REST error say the update may be stuck. The page shows the lock file's line, with the process id | Find out what that process waits on. Once you are sure it is stuck, end it; the next `cli.php` run carries the install on or undoes it. **Do not delete `owa-data/updating` while its process runs** |

### A newer release installed meanwhile

A release installed by hand while an older one waited for its window: the older one is deleted by the next release check, or by the first `cli.php` run in its window if that comes first. An unfinished install of it goes with it.

## The Updates screen

Requires `edit_settings`. It shows the installed version, whether automatic updates are on, what is staged and when it installs, and an unfinished install. Its buttons each queue a job that the scheduler runs within a minute; reload the page to see the result.

| Button | Runs | Does |
|---|---|---|
| **Check now** | `cmd=core-update-check` | A release check now |
| **Install now** | `cmd=core-update-ignore-window` | The staged release installs at the next scheduler run, whatever its window |
| **Cancel** | `cmd=core-update-unstage` | Deletes the staged release. The next release check stages it again unless automatic updates are off |

## Commands

| Command | Does |
|---|---|
| `cmd=core-update-status` | What automatic updates will do |
| `cmd=core-update-check` | A release check now. `--dry-run` only says which release it would stage |
| `cmd=core-update-ignore-window` | The staged release installs at the next scheduler run |
| `cmd=core-update-unstage` | Deletes the staged release. Refused while an install is unfinished |
| `cmd=core-update-stage version=<x.y.z>` | Stages one release, whatever the settings say |
| `cmd=core-update-install` | Installs the staged release now |

Each is on [[Command Line Interface|v2-Command-Line-Interface]].

### Installing by hand

These work whether automatic updates are on or off, as long as OWA was installed from a release package:

```bash
php cli.php cmd=core-update-stage version=2.0.3
php cli.php cmd=core-update-install
```

`core-update-install` runs the whole install in the foreground, as the user who runs it, and prints how it ended. It installs only a release newer than the installed one; `--force` installs the same release again, or an older one. For an older release, `core-update-stage` prints the `cmd=core-update-schema rollback=` commands to run first, since an older release cannot undo the newer one's schema updates.

A release staged by hand never installs itself. The release check leaves it alone for 24 hours, then stages what the settings choose in its place.

A release whose updates include one that must be installed by hand is staged by the release check, and the admins are told which update and the backup to take. Take it, then run `core-update-install`.

## Files

Under the data directory (`owa-data/`, or `OWA_DATA_DIR`):

| Path | Mode | Holds |
|---|---|---|
| `updating` | `0644` | The install lock, while it is held |
| `updates-<32 hex>/` | `0711` | Automatic updates' files. The name is random, so it cannot be guessed over the web |
| `updates-<32 hex>/staged.json` | `0644` | The staged release, and whether and when it installs |
| `updates-<32 hex>/install.json` | `0644` | An unfinished install: its attempts, the next retry and its last error |
| `updates-<32 hex>/staged/` | `0700` | The staged release (`staged.tmp/` while it downloads) |
| `updates-<32 hex>/backup/` | `0700` | The files an unfinished install replaced or deleted |

The two JSON files are readable by the web server user, for the **Updates** screen. Nothing that holds code is. With more than one `updates-*` directory, nothing is staged or installed until all but one are removed.

## Related

- [[Updating|v2-Updating]]: updating by hand, and applying schema updates
- [[File System Permissions|v2-File-System-Permissions]]: who owns and writes OWA's files
- [[Notifications|v2-Notifications]]: the bell, and the notices automatic updates raise
- [[Scheduled Jobs|v2-Scheduled-Jobs]]: the `core-update-check` job
