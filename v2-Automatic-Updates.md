> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. 1.x does not update itself.

OWA downloads and installs its own patch and minor releases. The scheduler's cron entry does the work, as the user it runs as; the web server never writes OWA's code. A major release is never installed automatically: it is announced in the bell, and you install it as on [[Updating|v2-Updating]].

The **Updates** screen (**Settings → Server configuration → Updates**) shows what automatic updates will do, and holds their settings. `php cli.php cmd=core-update-status` prints the same.

## What it needs

| | |
|---|---|
| A release package | OWA installed from `owa_<version>_packaged.tar`. An OWA directory inside a version control checkout (a `.git`, `.svn`, `.hg` or `.bzr` in it or any directory above it) is never updated automatically: update it with that. The bell still announces each release |
| The cron entry | `cli.php cmd=schedule-run` every minute, as on [[Scheduled Jobs|v2-Scheduled-Jobs]] |
| The cron user can write OWA's code | Every directory of it, since each file is written beside its target and renamed over it, and room on the disk for the release's files. See [[File System Permissions|v2-File-System-Permissions#owas-code]] |
| A `full` server | Only a server whose [[role|v2-Server-Roles]] is `full` updates itself. Update the others by hand |
| The release's requirements | PHP, its extensions, the database server and the constants the release needs, as the CLI sees them |
| Room in PHP's temporary directory | For both tarballs, about twice a release's size. Each is read there once, into a copy only the installing process can open (`sys_temp_dir` in the CLI's `php.ini`, else `TMPDIR`, else `/tmp`). `cmd=install` says when the CLI cannot write it, and every `core-update` run tries it: the job fails, and System Health shows the failure, until it can |
| The installed release's tarball | Downloaded once through the update host, from the listing or by its version, and kept: a failed install puts it back |

`cmd=core-update-status` says which of these is missing. A release that cannot be installed here is also a notice in the bell, e-mailed to the admins, naming what to fix; it is judged again every hour.

## Settings

<!-- BEGIN GENERATED: settings-auto_update -->

**Automatic Updates**

| Setting | Constant | Default | Type | Scopes | Stored in | Description |
|---|---|---|---|---|---|---|
| `auto_update` | `OWA_AUTO_UPDATE` | `true` | boolean | install | database | **Install Updates Automatically** — Whether OWA downloads and installs its own patch and minor releases. Never on a version control checkout, and never a major release. |
| `auto_update_level` | `OWA_AUTO_UPDATE_LEVEL` | `minor` | select; one of `Patch and minor releases`, `Patch releases only` | install | database | **Releases To Install** — Patch releases fix bugs and security problems; minor releases also add features. |
| `auto_update_days` | `OWA_AUTO_UPDATE_DAYS` | (empty) | text; Update Days is a list of days such as sat,sun: mon, tue, wed, thu, fri, sat or sun, separated by commas. | install | database | **Update Days** — The days an update may start on, such as sat,sun. Empty: any day. |
| `auto_update_window` | `OWA_AUTO_UPDATE_WINDOW` | `02:00-06:00` | text; Update Window is two times, HH:MM-HH:MM, such as 02:00-06:00. | install | database | **Update Window** — The time an update may start in, such as 02:00-06:00, in this installation's timezone; patches wait for it too. Empty: any time, as soon as a release is downloaded. |
| `auto_update_email_success` | `OWA_AUTO_UPDATE_EMAIL_SUCCESS` | `true` | boolean | install | database | **E-mail When An Update Installs** — Whether the admins are e-mailed when an update installs. A failed update is always e-mailed. |
| `admin_notice_email` | `OWA_ADMIN_NOTICE_EMAIL` | (empty) | text; Admin Notice E-mail Address is an e-mail address, or several separated by commas. | install | database | **Admin Notice E-mail Address** — Where notices for OWA's administrators are e-mailed, such as an update that installed or failed. Separate several with commas. Empty sends them to every admin user's address. |

<!-- END GENERATED: settings-auto_update -->

`auto_update_releases_url` (`OWA_AUTO_UPDATE_RELEASES_URL`) names the releases listing, in GitHub's format, and `auto_update_download_url` (`OWA_AUTO_UPDATE_DOWNLOAD_URL`) where every download comes from: `<url><version>/<file>`. Both default to OWA's update host. Both can be set only in `owa-config.php`, so a web admin cannot point the download elsewhere.

| The settings say | A release installs |
|---|---|
| A window, such as `02:00-06:00` | At the first release check inside it, on one of the **Update Days**, in the installation's timezone. A window that crosses midnight, such as `22:00-02:00`, belongs to the day it starts on. Patch releases wait for it too |
| No window | At the release check that downloads it, on any day. The days are not used without a window |

The release check runs every hour, so a window of an hour or more always has one. The window bounds when an install may **start**.

A change takes effect at the next release check, within an hour, or at once with **Check now**.

### What the release check sends

The default listing is `https://updates.openwebanalytics.com/releases`, OWA's update host, which redirects to GitHub's releases API. The request adds `from=<installed version>`, and the host's access logs count installations and their versions from it. Nothing else about the installation is sent: no site URL, no installation id. The listing is requested four times a day, six hours apart at times each installation keeps, with automatic updates on or off, because it also feeds the bell's release notifications. The tarball, its signature and `SHA256SUMS` are downloaded through the same host, from `https://updates.openwebanalytics.com/download/<version>/`, which redirects to the release's assets on GitHub; nothing is fetched from GitHub's addresses directly. The notices and the bell link to a release's notes as `https://updates.openwebanalytics.com/tag/<version>`, which redirects to its page on GitHub.

## How an update happens

One job, `core-update`, does everything, every hour.

### 1. The listing

Four of the day's runs, six hours apart, read the releases listing. The hours, and a wait of up to a minute before each request, are fixed per installation from a hash of its `OWA_AUTH_KEY`, so installations spread over the day rather than all asking at once, cloned ones included. The hash is never sent. Each stores any new release in the bell (see [[Notifications|v2-Notifications]]), then chooses the release to update to: the highest version that is newer than the installed one, in the same major version, not a draft or pre-release, a step **Releases To Install** allows, and shipping `owa_<version>_packaged.tar`.

It downloads that tarball through the update host, checks it against the SHA-256 GitHub's listing gives for it and checks its signature (see [Release signatures](#release-signatures)). It downloads the installed release's tarball the same way, once, since a failed install puts it back. Every other tarball is deleted.

### 2. The checks

Every run judges the newest downloaded release the settings allow, from its tarball: the requirements, and what the copy needs (the table above). A release with an update that must be installed by hand never installs itself: see [Installing by hand](#installing-by-hand). Outside the update window it waits.

### 3. The copy

Inside the window, or with none, the run takes the install lock and reads both tarballs once each, into a private temporary copy (memory up to 1 MB, a temporary file only this process holds beyond), checking each copy's SHA-256 against its signature. Everything after reads those copies, never the files in the data directory again. The copy waits until the run's other jobs have finished. Then the process writes the install marker, `owa-update.php`, and waits for every other run of `cli.php` already going to end, since one that started the installed release loads its code as it goes: each run holds a shared `flock()` on `cli.php` until it ends. Runs that start meanwhile stop at once, as during the copy; the web and tracking carry on. After 5 minutes it gives up, and the next release check tries again. Then it:

1. Writes each of the release's files that differs beside its target and renames it over it, `Core/Env.php` (which names the version) last.
2. Deletes the files the installed release's tarball ships and the new one does not.

Before the copy starts, the process stops itself loading any more of OWA's code, since what it would load now could be the new release's. It exits when the copy is done.

### 4. The finish

The next run of `cli.php`, normally the scheduler's within a minute, starts the new release and finishes the install before whatever it was asked to do, in three steps: `cmd=core-update-schema` (its schema updates), `cmd=publish-trackers`, and a release check of its own as a test, which fails only for a fault in OWA's code, not the network. Once all three pass, the admins are told it installed, by e-mail too while **E-mail When An Update Installs** is on, and it deletes the marker and the installed release's old tarball. A step that fails is a broken install: see [After the new release has started](#after-the-new-release-has-started).

### What is kept

The copy deletes only files the installed release shipped, and writes and deletes nothing in `owa-data/` (the release's `owa-data/index.php` files are for a new installation), so it never touches anything else in the OWA directory:

- `owa-config.php`
- `owa-data/`, and the directory `OWA_DATA_DIR` names
- the tracking bundles, `public/tracker/` or `tracker/` under `OWA_PUBLIC_PATH`
- a module directory that is not OWA's own, such as one you added
- your own files, such as `.htpasswd`, `.well-known/` or `robots.txt`

#### File modes

A file that is replaced keeps its mode; a file that is new takes the tarball's. OWA never changes the modes of your files. The cron user must be able to write every directory of OWA's code: each file is written beside its target and renamed over it. See [[File System Permissions|v2-File-System-Permissions#owas-code]].

**The database is not backed up.** Back it up yourself, or with `php cli.php cmd=backup` (see [[Command Line Interface|v2-Command-Line-Interface#backup]]).

## Release signatures

Every release is signed. The Release Packager signs each tarball with an Ed25519 key that only an approved packaging run can use, and publishes the signature beside it as `owa_<version>_packaged.tar.sig`. A release that is not signed, or not signed by one of the keys built into the installed release, is never kept and never installs.

| | |
|---|---|
| What is signed | A statement naming the version, the tarball and its SHA-256, so one release's signature cannot be offered for another |
| The keys | Two, in `Classes\AutoUpdate\Signature::TRUSTED`: the one releases are signed with and a spare kept offline. A key is retired by a release that no longer lists it |
| Needs | PHP's `sodium` extension in the CLI, which PHP bundles |
| When | At the download, and again by the installer, on the private copy it then reads and copies from. Putting a release back checks the SHA-256 the installer recorded in the install marker instead |

The SHA-256 says the download is the file the listing names. The signature says OWA's maintainers released it, so the check does not depend on where the listing or the tarball came from, nor on who could write the data directory since.

The web server can write the data directory, so where it runs as a user other than the cron user, it could replace a tarball there. That only makes an install or a put-back fail:

- The installer copies the files from the private copy it checked, so replacing the file after the check changes nothing.
- The install marker, `owa-update.php` in the OWA directory, records the SHA-256 of each tarball the installer checked. Putting the installed release back reads its tarball into a private copy and unpacks it only when it has that SHA-256. It checks no signature then, so a release that retires a signing key can still put its predecessor back.
- A link it puts in the data directory is never written through. Every file the cron user writes there (a download, its signature, `last-failure.json`) is created under a new random name and renamed into place, which replaces a link rather than following it, and the copy writes nothing in `owa-data/`.

## While an install runs

The copy takes seconds; the new release starts at the next scheduler run, within a minute.

| | Until the new release has started | Once it has started, while its schema updates run |
|---|---|---|
| Admin and report screens | HTTP 503, "OWA is updating. This takes a minute or two.", with `Retry-After: 60` | The updater, as for any pending schema update |
| `install.php` | HTTP 503, as above | As at any other time |
| REST API | HTTP 503, error code `busy` | As for any pending schema update |
| Tracking | `log.php` answers as usual and drops the beacon | Beacons are queued, and ingested once the schema updates are applied |
| `cli.php cmd=schedule-run` | Does nothing while the installer waits for the other runs and during the copy, and exits 0; the next run starts the new release | Waits for the install lock |
| Any other `cli.php` command | While the installer waits and during the copy: "OWA is installing an update; try again in a minute.", exit code 75. After it, the command starts the new release first | The same |

While the installer waits for the other runs of `cli.php` to end, nothing has changed yet: the admin screens, the REST API and tracking work as usual.

The install marker is `owa-update.php` in the OWA directory, beside `owa-config.php`, as WordPress keeps `.maintenance`. It is a PHP file that exits, so a request for it shows nothing, followed by one line naming the two releases and how far the install has got. The install lock is `owa-update-lock.php`, beside the marker, which only one process holds at a time: the run that installs, finishes or puts a release back. Like the marker, it is a PHP file that exits, followed by one line naming its holder.

## Failures and recovery

`php cli.php cmd=core-update-status` shows the state at any time: what is downloaded, why it does or does not install, a failed install, and one under way. The **Updates** screen shows the same. Every notice below is also in the bell; see [[Notifications|v2-Notifications#automatic-update-notices]] for which are e-mailed. A notice gives paths relative to the OWA directory, and a data directory elsewhere as "the data directory"; `cmd=core-update-status` and the CLI give them in full.

A release whose install failed and was put back is **tried again 6 hours later**, 3 attempts in all, since the cause is often passing: a restart, a full disk. After the third failure, or at once for a release that did not start, it is **skipped** until a newer one is listed or you install it by hand. Nothing installs while the updates directory cannot be written, as a failure there could not be recorded.

A failed install shows at once on the **Updates** screen, in `cmd=core-update-status` and in System Health, red, whether it was reverted or is broken. It is a notice in the bell and an e-mail to the admins only when it needs you:

| The install | Notice | Severity |
|---|---|---|
| was reverted, and is tried again | none until the last attempt fails | |
| was reverted, and is not tried again | "Installing OWA x failed" | warning |
| is broken: a step after the new release started failed | "Installing OWA x failed", at once | critical |

Each says what failed and why, then either that the install was reverted, with whether it is tried again, or that it is broken and needs attention now, with what to do. The notice ends with what the install did, a line for each check and step from the release check to the one that failed, so it shows where it stopped. The install marker carries those lines from one process to the next, and `last-failure.json` keeps them.

### Before anything is installed

The checks change nothing in the OWA directory, so nothing here needs undoing, and nothing is given up: the check keeps trying, every hour (a listing or download at each listing, four times a day), and the release installs once the cause is fixed. What stops it shows at once on the **Updates** screen, in `cmd=core-update-status` (with what the check did) and in System Health, red, for as long as it lasts. It is a notice and an e-mail only once it has lasted 12 hours, as long as three checks six hours apart, and then once: what failed and why, that nothing was changed and the installed release runs as before, and what the check did.

| Case | What OWA does | What you do |
|---|---|---|
| GitHub cannot be reached, or rate-limits the request | Nothing new is downloaded. What was downloaded before still installs. The next listing tries again | Nothing, unless it lasts. `php cli.php cmd=core-update` shows the error |
| The download fails, or its SHA-256 does not match GitHub's | Nothing is kept. Tried again at each listing | Check the server can reach `updates.openwebanalytics.com` and GitHub over HTTPS, and that the data directory has room |
| The release is not signed, or not by a key the installation trusts, or the CLI's PHP has no `sodium` extension | Nothing is kept, as for a failed download, naming the reason | A release without a valid signature is not one to install. If it is OWA's, report it. For `sodium`, install or enable PHP's sodium extension for the CLI |
| A downloaded tarball no longer matches its signature | Deleted, and nothing installs; the next listing downloads it again | Nothing. Something else wrote the data directory: find what |
| The release's asset was replaced on GitHub | Downloaded again | Nothing |
| A requirement is not met: PHP, an extension, the database server, a constant | Downloaded, and waits, naming each problem. Judged again every hour, and installed once they are fixed | Fix what it names |
| The CLI's PHP cannot write its temporary directory | Every `core-update` run fails, naming the directory; System Health shows the job as failed. Nothing is downloaded or installed | Set `sys_temp_dir` in the CLI's `php.ini` to a directory the cron user can write, or free space there |
| The cron user cannot write a directory the release writes in, or the disk is short of room | The same, naming one directory or the disk | Fix the ownership or modes (see [File modes](#file-modes)), or free space |
| The installed release's tarball cannot be downloaded | Waits: nothing installs without the way back | Check the server can fetch `https://updates.openwebanalytics.com/download/<installed>/owa_<installed>_packaged.tar` and its `.sig` |
| The release lacks a file the installer needs: `updater.php`, `cli.php`, `owa_env.php`, `Core/Env.php` or `Tar.php` | The same | Install it by hand, as on [[Updating\|v2-Updating]]. Releases before 2.0 have no `updater.php` |
| An update in the release must be installed by hand | Downloaded, never installed automatically. A notice and an e-mail naming the update and the backup to take | Take the backup, then `php cli.php cmd=core-install --version=<x.y.z>` |
| More than one `updates-*` directory in the data directory | Nothing is downloaded or installed | Delete all but one, or all of them: the next listing makes a new one |
| `owa-update-lock.php`, an `updates-*` directory or its `last-failure.json` belongs to another user than the one the scheduler runs as, such as the web server's | Nothing is downloaded or installed: `core-update` and `core-install` fail naming the file and both users, and System Health shows it red | If no install is running, delete it |
| A major release | Announced in the bell only | Install it by hand, as on [[Updating\|v2-Updating]] |

### During the copy

Until the new release has started, a failure puts the installed release back from its tarball, once it has the SHA-256 the install marker recorded, and the release is tried again 6 hours later, 3 attempts in all, then skipped. A release that did not start is skipped at once.

| Case | What OWA does | What you do |
|---|---|---|
| A file cannot be written or deleted (a full disk, a file in the way) | Put back at once, by the same process, and tried again 6 hours later. A notice once the third attempt fails | Fix the cause the notice names. To install it now: `php cli.php cmd=core-install --version=<x.y.z>` |
| The process is killed, or the server restarts | The marker says the copy was under way, with no installer holding the lock. The next `cli.php` run puts the installed release back, and the release is tried again 6 hours later | Nothing |
| The new release does not start (a fatal error loading it) | The next two `cli.php` runs try to start it; the third puts the installed release back | Report it; the next release fixes it, and installs as usual |
| Putting the installed release back fails | The marker stays, so the site answers 503 and every `cli.php` run says what failed. No notice: OWA cannot start to raise one | Download the installed release again, from `https://updates.openwebanalytics.com/download/<installed>/owa_<installed>_packaged.tar`, unpack it over the OWA directory as the cron user, then delete `owa-update.php`. Not the copy in `owa-data/updates-*/`: it may be what failed |

### After the new release has started

From here nothing is undone: the schema updates may already have run, and the old release cannot read the new schema.

| Case | What OWA does | What you do |
|---|---|---|
| The process is killed during the schema updates | The next `cli.php` run takes the lock over and runs the rest, taking back the lease the killed run held on them | Nothing |
| Finishing stops three times (a fatal error, memory) | A broken install: recorded with the step it was on, and the marker deleted. OWA runs as after a failed schema update | Fix the cause the notice names, then `php cli.php cmd=core-update-schema` |
| A schema update fails | A broken install. The new release's files stay. Admin screens open the updater, beacons are queued, and no scheduled job runs but `core-update`, so reports wait | Fix the cause the notice names, then `php cli.php cmd=core-update-schema`: once nothing is pending it runs the rest of the finish (the tracking bundles, the release check), and the install is complete: the failure record and the replaced release's tarball go. A newer release still installs |
| Republishing the tracking bundles fails | A broken install: OWA runs, with the bundles as they were | Fix the cause, then `php cli.php cmd=core-update-schema`, which finishes the install |
| The new release cannot run its own release check | A broken install: it may not install the release that fixes it | Install that release by hand once it is out |

In each case the run that was finishing exits 1, and no "installed" notice is raised.

### The lock

| Case | What OWA does | What you do |
|---|---|---|
| The process holding the lock died | The next `cli.php` run takes the lock over. Where `flock()` does not work, it waits until the lock file is 10 minutes old | Nothing |
| The installer died waiting for the other runs | Nothing had changed: the next `cli.php` run deletes the marker | Nothing |
| Other runs of `cli.php` last more than 5 minutes | Nothing is installed; the next release check tries again, so a long command run by hand holds the install off until it ends. Where `flock()` does not work, the copy does not wait for them | Nothing |
| The update has not finished for over two hours | The 503 page and the REST error say it may be stuck | `php cli.php cmd=core-update-status` says how far it got |
| The install marker, `owa-update.php`, cannot be read | The site answers 503, and every `cli.php` run exits 1 saying so | If no install is running, delete `owa-update.php` |

### A newer release installed meanwhile

A release installed by hand while an older one waited for its window: nothing installs the older one, and its tarball is deleted once the install finishes.

## The Updates screen

Requires `edit_settings`. It shows the installed version, whether automatic updates are on and when they install, a downloaded release, and a failed install. Its buttons each queue a job that the scheduler runs within a minute; reload the page to see the result.

| Button | Runs | Does |
|---|---|---|
| **Check now** | `cmd=core-update` | A release check now: it lists the releases, and installs if the window allows |
| **Install now** | `cmd=core-install --version=<x.y.z>` | Fetches the downloaded release the screen names again by its version and installs it, whatever the update window says. Shown only when one is downloaded |

## Commands

| Command | Does |
|---|---|
| `cmd=core-update-status` | What automatic updates will do |
| `cmd=core-update` | The automatic update now, as the scheduler runs it. `--dry-run` only says which release it would install |
| `cmd=core-install --version=<x.y.z>` | Fetches that release by its version through the update host and installs it now, whatever the settings say; with `--force`, even one not newer than the installed release |

Each is on [[Command Line Interface|v2-Command-Line-Interface]].

### Installing by hand

This works whether automatic updates are on or off, as long as OWA was installed from a release package:

```bash
php cli.php cmd=core-install --version=2.0.3
```

`--version` fetches the release's tarball and signature by its version through the update host, every time, so any release in the installed major can be named; the signature is what proves it. The listing is read only to download the installed release's tarball when it is missing. It copies the files when the command has finished, and says so; the next `cli.php` run starts the new release and finishes, as the scheduler's would. It installs only a release newer than the installed one; `--force` installs the same release again, or an older one, but never one older than the database schema: it prints the `cmd=core-update-schema rollback=` commands to run first instead. A failed install of that release is forgotten, so automatic updates no longer skip it.

## Files

| Path | Mode | Holds |
|---|---|---|
| `owa-update.php`, in the OWA directory | `0644` | The install marker, while an install is under way |
| `owa-update-lock.php`, in the OWA directory | `0644` | The install lock, while it is held |
| `updates-<32 hex>/`, in the data directory | `0755` | Automatic updates' downloads |
| `updates-<32 hex>/owa_<version>_packaged.tar` and `.sig` | `0600` | A release, checked: the installed one, and one to install |
| `updates-<32 hex>/last-failure.json` | `0644` | The release whose install failed, and why |

The web server user can list the directory and read the JSON file, for the **Updates** screen. It writes nothing there. With more than one `updates-*` directory, nothing is downloaded or installed until all but one are removed.

## Related

- [[Updating|v2-Updating]]: updating by hand, and applying schema updates
- [[File System Permissions|v2-File-System-Permissions]]: who owns and writes OWA's files
- [[Notifications|v2-Notifications]]: the bell, and the notices automatic updates raise
- [[Scheduled Jobs|v2-Scheduled-Jobs]]: the `core-update` job
