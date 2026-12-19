`cli.php` runs OWA's administration commands from a shell. Run it as the [[user that owns the installation's files|File-System-Permissions]], the account the scheduler's cron entry runs as. A file a command writes as another user may not be writable by the scheduler.

## How a command runs

- **Only from a shell.** Requested over HTTP, `cli.php` answers 404.
- **Not as root.** Run as root, `cli.php` refuses before anything loads, exits 2, and names the user OWA's files belong to: `sudo -u <owner> php cli.php ...`. `--allow-root`, or `OWA_CLI_ALLOW_ROOT=1` in the environment, runs it as root anyway.
- **As an administrator.** A command runs with the `admin` role. A command that lists a capability below refuses when the `admin` role lacks it, which can happen only if the `capabilities` setting has been changed.
- **Not while schema updates are pending.** On a server with a database, every command except `core-update-schema`, `core-update`, `core-install`, `core-update-status`, `backup`, `property`, `schedule-run` and `schedule-status` answers `Cannot perform action. OWA Updates required.` until `php cli.php cmd=core-update-schema` has run. `schedule-run` runs only the jobs registered to run meanwhile, `core-update`, and refuses any other. `schedule-status` reports the pending updates. An update refused because two live Properties share a domain names them: archive one with `property id=<property id> --archive`, then run `core-update-schema` again.
- **Only on its server roles.** Each command below lists the [[server roles|Server-Roles]] it runs on. On any other it is refused and exits 1. `server-check` and `instance-info` run on every role.
- **Not when the endpoint is off.** `cli.php` does nothing when the `disableAllEndpoints` [[setting|Settings]] is true or `disabledEndpoints` lists `cli.php`.
- **`version-info` is the exception.** It runs without OWA booted: on every server role, with no `owa-config.php` or database, while schema updates are pending and when the endpoint is off. The shell, root and argument rules still apply.

An argument is written `name=value` or `--name=value`. A switch is written `--name`.

A command takes only the arguments its reference below lists. Given any other, it does nothing, names the argument, and exits 2.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | The command did what it was asked, or declined on purpose and said why. |
| 1 | The command failed, this server's role does not run it, or schema updates are pending. |
| 2 | The command line is wrong: no `cmd=`, a command that does not exist, an argument the command does not take, or a value it cannot read. Also a run as root without `--allow-root`, or `--quiet` with `--verbose`. |
| 75 | An automatic update is being installed: try again in a minute. `schedule-run` exits 0 instead, and says nothing. |

## Output and the log

A command prints its result to standard output. What it logs goes to the [[error log|Troubleshooting#the-error-log]] and, from the levels below, to standard error. Every command takes these switches. `version-info` prints its result even with `--quiet`.

| Switch | Standard output | Standard error |
|---|---|---|
| None | The result | Warnings and errors. `core-update-schema` and `core-install` also show notices |
| `--quiet` | Nothing | Errors |
| `--verbose` | The result | Info and above. Debug too when `OWA_DEBUG` is true |

The switches change what is shown, not what is written to the error log: [[`OWA_LOG_LEVEL`|Configuration#constants-you-may-want]] sets that.

A `schedule-run` tick prints nothing unless a job fails or something is logged at warning or above, so cron mails only then. A job's result is kept for `schedule-status`.

## Commands you will use most

| Task | Command |
|---|---|
| The cron entry: run the scheduled jobs that are due | `php cli.php cmd=schedule-run`, every minute |
| Apply schema updates after deploying new code | `php cli.php cmd=core-update-schema` |
| Check the whole installation | `php cli.php cmd=instance-info` |
| Find out why a scheduled job is behind | `php cli.php cmd=schedule-status` |
| Rebuild reports for a range of days | `php cli.php cmd=cube-rebuild from=<yyyymmdd>` |
| Make an application password for a script | `php cli.php cmd=app-password-create user=<user id> name=<name>` |
| Check an installation's tables and file modes | `php cli.php cmd=core-install` |

## Backups

`php cli.php cmd=backup scope=<application|data|all>` writes OWA's tables to a gzipped SQL file, mode 0600.

- **What it holds.** Every table under OWA's prefix except the cubes, which `cube-rebuild` rebuilds from events, and the 1.x tracking tables, which `v1-drop` removes. `scope=application` and `scope=data` hold the tables each module's entities put in that group. `scope=all` holds both, and every table no entity owns, such as one a pending update is about to rename. The summary lists the tables left out and the tables no entity owns.
- **Where it is written.** `dir=<path>`, or `OWA_BACKUP_DIR`. A directory inside OWA's directory, or inside `public_path` when that is set, is refused. OWA does not look for the web server's document root: keep the directory outside it.
- **When.** It runs while schema updates are pending, so it can be taken before `core-update-schema`.

## Command reference

> The reference below is generated from the code. To change it, change the code; an edit to a generated section is overwritten.

<!-- BEGIN GENERATED: cli -->

Run every command from the installation directory:

```bash
php cli.php cmd=<command> [argument=value ...] [--switch ...]
```

A switch can also be written `switch=1`.

- [`activate`](#activate) — Installs and activates a module.
- [`add-site`](#add-site) — Adds a tracked website or app as a Profile, under an existing Property or a new one.
- [`app-password-create`](#app-password-create) — Makes an application password for a user and prints it.
- [`app-password-list`](#app-password-list) — Lists a user's application passwords, with the id app-password-revoke takes.
- [`app-password-revoke`](#app-password-revoke) — Revokes a user's application password, or all of them.
- [`backup`](#backup) — Writes OWA's tables to a gzipped SQL file, mode 0600, for restoring outside OWA.
- [`change-password`](#change-password) — Sets a user's password.
- [`core-install`](#core-install) — Installs OWA.
- [`core-update`](#core-update) — Automatic updates: stores new OWA releases as notifications, then finds the release this installation updates to, downloads and verifies it, checks that it can be installed here, and installs it if the settings allow.
- [`core-update-schema`](#core-update-schema) — Applies pending schema updates for every module, in order.
- [`core-update-status`](#core-update-status) — Shows what automatic updates will do: the settings in effect, each downloaded release and whether it can be installed, a failed install, and an install under way.
- [`cube-rebuild`](#cube-rebuild) — Rebuilds the reporting cubes from the raw event table, one partition at a time.
- [`custom-dimension-apply`](#custom-dimension-apply) — Adds the columns of newly registered custom dimensions to the reporting cubes.
- [`custom-dimension-deregister`](#custom-dimension-deregister) — Removes a custom dimension from a Property, and drops its cube column with the values in it.
- [`custom-dimension-list`](#custom-dimension-list) — Lists registered custom dimensions and how many more each Property has room for.
- [`custom-dimension-register`](#custom-dimension-register) — Registers a collected key as a custom dimension, adding a column to the Property's reporting cube.
- [`deactivate`](#deactivate) — Deactivates a module.
- [`drain-tracker-ingest`](#drain-tracker-ingest) — Ingests the beacons waiting in the tracker-ingest queue, until it is empty or the time budget runs out.
- [`fetch-exchange-rates`](#fetch-exchange-rates) — Fetches the European Central Bank's daily reference rates that revenue in other currencies is converted at.
- [`geoip-update-db`](#geoip-update-db) — Downloads the MaxMind GeoLite2 database that IP lookups resolve against.
- [`instance-info`](#instance-info) — Prints one read-only report on the whole installation: versions, scheduler, retention, partitions and the other things that fail without an error.
- [`jobs`](#jobs) — Lists the one-off job queue.
- [`jobs-forget`](#jobs-forget) — Deletes one job from the one-off job queue.
- [`jobs-prune`](#jobs-prune) — Deletes finished one-off jobs: done ones after 7 days, failed ones after 30.
- [`jobs-retry`](#jobs-retry) — Makes a failed one-off job due now, with its attempts cleared.
- [`partition-drop`](#partition-drop) — Drops partitions holding only data older than a cutoff.
- [`partition-reorganize`](#partition-reorganize) — Changes the partition granularity of the event tables, one month at a time.
- [`partition-rotate`](#partition-rotate) — Adds the partitions ahead, merges old periods, and drops what the retention settings say not to keep.
- [`partition-status`](#partition-status) — Reports how each partitioned table is laid out: what it covers, at what granularity, how much of the partition ceiling it uses, what is in the catch-all and how long the lead lasts.
- [`property`](#property) — Shows a Property's state, or archives or restores it.
- [`prune-event-queue-archives`](#prune-event-queue-archives) — Deletes archived files of the file-based event queues.
- [`publish-trackers`](#publish-trackers) — Publishes the Profiles' tracking bundles that are not current.
- [`reset-secrets`](#reset-secrets) — Replaces OWA_NONCE_KEY, OWA_NONCE_SALT, OWA_AUTH_KEY and OWA_AUTH_SALT in owa-config.php with new random values; changes nothing unless each is defined exactly once.
- [`schedule-run`](#schedule-run) — Runs every scheduled job that is due.
- [`schedule-status`](#schedule-status) — Reports what the scheduler is doing and, for a job that is behind, the first cause that explains it.
- [`server-check`](#server-check) — Prints this server's role, what it serves and anything owa-config.php is missing for the role, then runs the checks the role uses: the database, the scheduler, the tracking queue, the tracking URL and the REST API.
- [`strings-extract`](#strings-extract) — Writes the English string catalogue, conf/strings/en.php, from the CoreAPI::t() and CoreAPI::tn() calls in the code and the OWA.l() and OWA.ln() calls in the reporting JavaScript.
- [`tables-cleanup`](#tables-cleanup) — Reports the tables under OWA's prefix that this version does not use, such as a retired 1.x table, a removed module's, or the cube of a Property that no longer exists; with --drop, drops them.
- [`tracker-ingest-provision`](#tracker-ingest-provision) — Creates the tracker-ingest queue and its dead-letter queue, or confirms they exist.
- [`tracker-ingest-replay`](#tracker-ingest-replay) — Sends the tracker-ingest dead letters that decode back to the intake, and deletes those older than raw_retention_months.
- [`v1-drop`](#v1-drop) — Reports the 1.x tracking tables and what they hold; with --drop, drops them.
- [`version-info`](#version-info) — Prints what this code is as JSON: its version, what it needs of a server, each module's schema and every schema update, with whether its rollback restores what it changed.

### activate

Installs and activates a module.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `module=<name>` | A module's name. | Required | The module's name. |

### add-site

Adds a tracked website or app as a Profile, under an existing Property or a new one.

Requires the `edit_sites` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `domain=<url>` | Text. |  | Required for a website. Its domain. |
| `name=<text>` | Text. |  | Required unless property-id= is given. Names the new Property. |
| `property-id=<id>` | An existing Property's id. |  | Add the Profile to this existing Property instead of creating one. |
| `stream-type=<web\|app>` | One of `web`, `app`. | `web` | What the Profile observes. |
| `app-id=<id>` | Text. |  | Required for an app. Its bundle ID or package name. |
| `description=<text>` | Text. |  | A description. |
| `site-family=<text>` | Text. |  | A family name to group it under. |

### app-password-create

Makes an application password for a user and prints it. It is shown once and cannot be retrieved later.

Requires the `edit_users` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `user=<user id>` | An existing user's user id. | Required | The user the password authenticates as. |
| `name=<name>` | Text. | Required | A name for what will use it, shown in the user's list of application passwords. |

### app-password-list

Lists a user's application passwords, with the id app-password-revoke takes.

Requires the `edit_users` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `user=<user id>` | An existing user's user id. | Required | The user whose passwords to list. |

### app-password-revoke

Revokes a user's application password, or all of them. Anything using one stops working immediately.

Requires the `edit_users` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `user=<user id>` | An existing user's user id. | Required | The user the password belongs to. |
| `id=<id>` | Text. |  | The password's id, from app-password-list. Required unless --all is given. |
| `--all` | A switch. |  | Revoke every application password the user has. |

### backup

Writes OWA's tables to a gzipped SQL file, mode 0600, for restoring outside OWA. The cubes are never included (cmd=cube-rebuild rebuilds them), nor are the 1.x tracking tables (cmd=v1-drop removes them); the summary lists both, and the tables no entity owns. Refused before the 1.x migration has run.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `scope=<application\|data\|all>` | One of `application`, `data`, `all`. | Required | application: configuration, users, Properties, goals, settings, notices, jobs. data: the tables tracking writes. Each module's entities declare which a table is in. all: both, and every other table under OWA's prefix, such as one a pending update is about to rename. |
| `dir=<path>` | Text. |  | The directory to write to, outside OWA's directory. Defaults to OWA_BACKUP_DIR. |

### change-password

Sets a user's password.

Requires the `edit_settings` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `user=<user id>` | An existing user's user id. | Required | The user name of the account. |
| `password=<password>` | Text. | Required | The new password, at least 6 characters and at most 72 bytes. |

### core-install

Installs OWA. With no installation yet (owa-config.php must exist), gives owa-config.php a generated OWA_SECRET where it has none or the example one, then sets up the database: the schema, the first admin and the first tracked website, then the data directory's permissions. The admin's password is generated and printed once, unless --password-stdin is given. On an installed system with no release named, in this order: the permissions are checked, missing tables are created, pending schema updates are applied as cmd=core-update-schema applies them, and stale tracking bundles are republished as cmd=publish-trackers does. The admin and the sites are not changed. A module with tables but no recorded schema version stops it, unless --force is given. With --version or --file, installs that release's code, whatever the automatic update settings say: fetched by its version through OWA's update host (auto_update_download_url), or read from a tarball, and checked against its signature either way. Any release can be named whose requirements this server meets and which installs over the installed release (its upgrades_from); a newer major version too. Copies its files when the command has finished, and the next run of cli.php runs its schema updates and republishes the tracking bundles. In each directory the release ships, files it does not ship are deleted. A copy that fails puts the installed release back. Clears a failed install of it, which automatic updates skip.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `user-id=<name>` | Text. |  | A new installation: the admin account's user name. Required there. |
| `email-address=<email>` | Text. |  | A new installation: the admin account's email address, used for password recovery. Required there. |
| `domain=<url>` | Text. |  | A new installation: the domain of the first website to track. Required there. |
| `description=<text>` | Text. |  | A new installation: a description of the first website. |
| `site-family=<text>` | Text. |  | A new installation: a family name to group the first website under. |
| `--password-stdin` | A switch. |  | A new installation: read the admin account's password from standard input, one line, at least 6 characters and at most 72 bytes, in place of a generated one. |
| `web-group=<group>` | Text. |  | The group the web server runs as, which owa-data/logs/ is given. Default: the OWA directory's group. |
| `--version=<x.y.z>` | Text. |  | An installed system: the release to install, fetched through the update host. |
| `--file=<path>` | Text. |  | An installed system: the release in this tarball, installed with no network request. Its version is read from it. |
| `--sig=<path>` | Text. |  | With --file: the tarball's signature. Default: the tarball's path with .sig added. |
| `--force` | A switch. |  | With --version or --file: install a release older than the installed one. The installed release again needs no --force: it is reinstalled, copying the files that differ. Never one older than the database schema: the rollbacks to run first are listed instead. With no release named: each module with tables but no recorded schema version has its tables renamed <table>_before_<yyyymmddHHMMSS>, not dropped, and is installed fresh. When that module is Base, it is a new installation, and the setup arguments are required. |

### core-update

Automatic updates: stores new OWA releases as notifications, then finds the release this installation updates to, downloads and verifies it, checks that it can be installed here, and installs it if the settings allow. Runs on the scheduler every hour as core-update, listing the releases four times a day. A copy that fails puts the installed release back. To install one release by hand: cmd=core-install.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--dry-run` | A switch. |  | Only say which release automatic updates would install: nothing is downloaded, written or installed. |
| `--scheduled` | A switch. |  | Set by the scheduler: the releases are listed only in four of the day's hours, and nothing is said. |

### core-update-schema

Applies pending schema updates for every module, in order. When an update needs a choice from the operator, it stops and says what to run.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--list-pending` | A switch. |  | List the modules with pending updates, and apply nothing. |
| `apply=<module>.<sequence>` | Text. |  | Apply one update. |
| `rollback=<module>.<sequence>` | Text. |  | Roll back one update. |
| `--force` | A switch. |  | With apply=: apply out of sequence. |
| `since=<cutoff>` | A date, yyyymmdd, or a period back from today, such as `90days`, `18m` or `2years`. |  | For the 1.x history migration: migrate events newer than a date (yyyymmdd) or a period such as 2years. |
| `--all` | A switch. |  | For the 1.x history migration: migrate everything. |

### core-update-status

Shows what automatic updates will do: the settings in effect, each downloaded release and whether it can be installed, a failed install, and an install under way.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

```bash
php cli.php cmd=core-update-status
```

Takes no arguments.

### cube-rebuild

Rebuilds the reporting cubes from the raw event table, one partition at a time. With no property=, covers every existing cube and every Property with raw events in the range, creating a cube on a Property's first data. Dates select partitions, so a range is widened to the whole partitions it touches.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `from=<yyyymmdd>` | A date, yyyymmdd. |  | First date to rebuild. With no to=, the range runs through today. With no dates at all, the range is yesterday and today, and a cube that is behind is caught up from its oldest unsettled partition. |
| `to=<yyyymmdd>` | A date, yyyymmdd. Not before `from=`. |  | Last date to rebuild, inclusive. With no from=, the range starts today. |
| `days=<n>` | A whole number of at least 1. |  | The last n days, today included. Ignored when from= or to= is given. |
| `property=<id>` | An existing Property's id. |  | Rebuild only this Property's cube, whether or not it has collected anything in the range. |
| `--dry-run` | A switch. |  | Print each partition's build statement, and change nothing. Says whether a missing cube would be created. |
| `--steps` | A switch. |  | After each partition, print the time and row count of every build step. |

### custom-dimension-apply

Adds the columns of newly registered custom dimensions to the reporting cubes. Runs on the scheduler as apply-custom-dimensions.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `property=<id>` | An existing Property's id. |  | Bring only this Property's cube into line with its registrations, dropping the columns of removed dimensions as well as adding new ones. Without it, only cubes with a registration pending or failed are changed, so a cube whose only change is a removal waits for its next build. |

### custom-dimension-deregister

Removes a custom dimension from a Property, and drops its cube column with the values in it. The collected values stay in the raw events, so registering again and rebuilding brings them back.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `property=<id>` | An existing Property's id. | Required | The Property. |
| `key=<key>` | Text. | Required | The collected key to stop reporting on. |
| `--defer` | A switch. |  | Remove the registration now and leave the column drop to the next build or apply job. |

### custom-dimension-list

Lists registered custom dimensions and how many more each Property has room for.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `property=<id>` | An existing Property's id. |  | List only this Property's. Defaults to every Property that has one. |

### custom-dimension-register

Registers a collected key as a custom dimension, adding a column to the Property's reporting cube. Existing rows are not backfilled; rebuild the range with cube-rebuild to fill them.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `property=<id>` | An existing Property's id. | Required | The Property. |
| `key=<key>[,<key>...]` | One or more, separated by commas. | Required | The collected key, or several separated by commas, which are added in one table rebuild. |
| `scope=<event\|user>` | One of `event`, `user`. | Required | event reads the value from each event; user reads it from the visitor store. |
| `type=<string\|integer\|decimal>` | One of `string`, `integer`, `decimal`. | `string` | The column type. |
| `label=<text>` | Text. |  | The name shown in reports. Only with a single key. |
| `--defer` | A switch. |  | Record the registration and leave the column to the next build or apply job. |
| `--dry-run` | A switch. |  | Report what would be registered, and change nothing. |

### deactivate

Deactivates a module.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `module=<name>` | A module's name. | Required | The module's name. |

### drain-tracker-ingest

Ingests the beacons waiting in the tracker-ingest queue, until it is empty or the time budget runs out. First forwards any beacons the queue refused and the file queue kept. Runs on the scheduler every minute.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `collector`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `seconds=<seconds>` | A number of seconds of at least 1. | `45` | Time budget in seconds. |
| `--forward-only` | A switch. |  | Only forward the beacons the file queue kept to the tracker-ingest queue, without ingesting. For a collector, from cron. |
| `--scheduled` | A switch. |  | Set by the scheduler. A scheduled run reports only when it did something. |

### fetch-exchange-rates

Fetches the European Central Bank's daily reference rates that revenue in other currencies is converted at.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

Available while the `currency_conversion` module is active.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--history` | A switch. |  | Fetch every day since 1999 rather than the last 90. Done without it when no rate is stored. |

### geoip-update-db

Downloads the MaxMind GeoLite2 database that IP lookups resolve against. Needs a MaxMind licence key.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

Available while the `maxmind_geoip` module is active.

| Argument | Value | Default | Description |
|---|---|---|---|
| `license-key=<key>` | Text. |  | The licence key. Defaults to the module's db_license_key, then ws_license_key, setting. |
| `edition=<GeoLite2-City\|GeoLite2-Country>` | One of `GeoLite2-City`, `GeoLite2-Country`. |  | The edition to download. Defaults to the one the module reads. |
| `--force` | A switch. |  | Download even when the local copy is as new as MaxMind's. |
| `--dry-run` | A switch. |  | Report what would be downloaded, and write nothing. |
| `--scheduled` | A switch. |  | Set by the scheduler. Skips quietly without a licence key, counts an already current copy as success, never downloads when MaxMind's update check fails while a local copy exists, and waits a day after a download that did not install. |

### instance-info

Prints one read-only report on the whole installation: versions, scheduler, retention, partitions and the other things that fail without an error. Exits 0 whatever it finds unless strict=1.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `collector`, `api`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--strict` | A switch. |  | Exit non-zero when anything is in a FAIL state, for monitoring. |
| `--no-color` | A switch. |  | Plain output with no colour. Also off when NO_COLOR is set. |

### jobs

Lists the one-off job queue.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `status=<pending\|running\|failed\|done>` | One of `pending`, `running`, `failed`, `done`. |  | List only jobs in this state. |
| `limit=<n>` | A whole number of at least 1. | `50` | How many to list. |

### jobs-forget

Deletes one job from the one-off job queue.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `id=<id>` | Text. | Required | The job to delete. |

### jobs-prune

Deletes finished one-off jobs: done ones after 7 days, failed ones after 30. Runs on the scheduler as prune-job-queue.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

```bash
php cli.php cmd=jobs-prune
```

Takes no arguments.

### jobs-retry

Makes a failed one-off job due now, with its attempts cleared.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `id=<id\|all>` | Text. | Required | The job to retry, or all for every failed job. |

### partition-drop

Drops partitions holding only data older than a cutoff. A partition that straddles the cutoff is kept, and the command reports the date before which data no longer exists. Not bound by the retention settings.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `older-than=<cutoff>` | A date, yyyymmdd, or a period back from today, such as `90days`, `18m` or `2years`. | Required | A date (yyyymmdd) or a period back from today, such as 12months, 18m or 2years. |
| `only=<raw\|cubes>` | One of `raw`, `cubes`. |  | Drop from the raw event tables only, or from every reporting cube only. |
| `property=<id>` | An existing Property's id. |  | Drop only from this Property's cube. |
| `table=<name>` | Text. |  | Drop only from this table. |
| `--force` | A switch. |  | Proceed when every historical partition of a table would be dropped. |
| `--dry-run` | A switch. |  | Report what would be dropped, and change nothing. |

### partition-reorganize

Changes the partition granularity of the event tables, one month at a time. On a reporting cube the daily front is left to partition-rotate.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `granularity=<monthly\|half-month\|quarter-month\|daily>` | One of `monthly`, `half-month`, `quarter-month`, `daily`. | Required | The new partition size. daily is refused for a cube. |
| `from=<yyyymmdd>` | A date, yyyymmdd. |  | Reorganize from this date. |
| `to=<yyyymmdd>` | A date, yyyymmdd. Not before `from=`. |  | Reorganize up to this date. |
| `table=<name>` | Text. |  | Reorganize only this table. |
| `--force` | A switch. |  | Proceed when the result needs more partitions than the ceiling allows. |
| `--dry-run` | A switch. |  | Report the plan, and change nothing. |

### partition-rotate

Adds the partitions ahead, merges old periods, and drops what the retention settings say not to keep. Runs on the scheduler daily as rotate-partitions. How much is kept is set by raw_retention_months and each Property's cube_retention_months.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `months-ahead=<n>` | A whole number of at least 1. | `12` | How many months of future partitions to keep. |
| `granularity=<monthly\|half-month\|quarter-month\|daily>` | One of `monthly`, `half-month`, `quarter-month`, `daily`. |  | Granularity for new lead partitions. Defaults to what each table is on. |
| `table=<name>` | Text. |  | Rotate only this table. |
| `--force` | A switch. |  | Proceed when a table would go over the partition ceiling, or carve a cube's populated partition into days. |
| `--dry-run` | A switch. |  | Report what a run would do now, and change nothing. |
| `raw-months=<n>` | A whole number of at least 0. |  | With --dry-run: what keeping n months of raw events would do. 0 keeps everything. |
| `cube-months=<n>` | A whole number of at least 0. |  | With --dry-run: what keeping n months in the cubes would do. 0 keeps everything. |
| `property=<id>` | An existing Property's id. |  | With --dry-run and cube-months=: try the window on this Property's cube. |

### partition-status

Reports how each partitioned table is laid out: what it covers, at what granularity, how much of the partition ceiling it uses, what is in the catch-all and how long the lead lasts. Read-only.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `table=<name>` | Text. |  | Report only this table. |

### property

Shows a Property's state, or archives or restores it. Archiving archives its Profiles and queues the removal of their tracking bundles, as the Property screen's delete does; restoring brings back the Profiles archived with it and queues their bundles. The scheduler writes the bundles. Name the Property by id= or by domain=, and give one of --status, --archive or --restore.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `id=<property id>` | An existing Property's id. |  | The Property. Required for an app Property, which has no domain. |
| `domain=<domain>` | Text. |  | The Property with this domain, compared as OWA compares hosts: case, a scheme, a port and a leading www. are ignored. When more than one Property has it, each is shown and nothing is done. |
| `--status` | A switch. |  | Print the Property: its name, whether it is live or archived, its Profiles and its cube. Changes nothing. |
| `--archive` | A switch. |  | Archive the Property and its live Profiles, and queue the removal of the Profiles' tracking bundles. |
| `--restore` | A switch. |  | Restore an archived Property and the Profiles archived with it, and queue their tracking bundles. Refused while another live Property has its domain. |

### prune-event-queue-archives

Deletes archived files of the file-based event queues.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `queues=<name>[,<name>...]` | One or more, separated by commas. |  | The queues to prune. Defaults to every registered queue. |
| `interval=<seconds>` | A number of seconds of at least 1. | `86400` | Age beyond which an archive is deleted. |
| `--scheduled` | A switch. |  | Set by the scheduler. Deletes only archives older than raw_retention_months, and none when it is not set; interval= is ignored. |

### publish-trackers

Publishes the Profiles' tracking bundles that are not current. Saves and cmd=core-update-schema publish on their own; run it after a change neither sees, such as a config-file constant.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--force` | A switch. |  | Publish every bundle, current or not. |
| `site=<id>` | An existing live web Profile's site id. |  | Publish only this Profile's bundle: a live web Profile. |

### reset-secrets

Replaces OWA_NONCE_KEY, OWA_NONCE_SALT, OWA_AUTH_KEY and OWA_AUTH_SALT in owa-config.php with new random values; changes nothing unless each is defined exactly once. This ends signed-in sessions, application passwords and the revoke links in their e-mails (OWA_AUTH_*), and outstanding nonces and overlay links (OWA_NONCE_*): a form on a page already open must be reloaded. Password reset and invitation links keep working. OWA_SECRET is never changed: it names this server's private files.

Requires the `edit_settings` capability.

Runs on server roles: `full`.

```bash
php cli.php cmd=reset-secrets
```

Takes no arguments.

### schedule-run

Runs every scheduled job that is due. The one command that belongs in cron, every minute.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--dry-run` | A switch. |  | Report what would run, release or prune, and change nothing. |
| `job=<name>` | Text. |  | With --force or --force-release: the job to act on. |
| `--force` | A switch. |  | With job=: run the job now, whatever its schedule. |
| `--force-release` | A switch. |  | With job=: drop a lock left by a process that died. |
| `--prune-orphans` | A switch. |  | Forget the state of jobs that are no longer registered. |

### schedule-status

Reports what the scheduler is doing and, for a job that is behind, the first cause that explains it. Read-only.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `format=<markdown>` | One of `markdown`. |  | Print the registered jobs as a Markdown table instead. |

### server-check

Prints this server's role, what it serves and anything owa-config.php is missing for the role, then runs the checks the role uses: the database, the scheduler, the tracking queue, the tracking URL and the REST API. On a collector it sends one test message to the queue, which the drain deletes. Exits 1 when something is missing or a check fails.

Requires the `edit_modules` capability.

Runs on server roles: `full`, `collector`, `api`.

```bash
php cli.php cmd=server-check
```

Takes no arguments.

### strings-extract

Writes the English string catalogue, conf/strings/en.php, from the CoreAPI::t() and CoreAPI::tn() calls in the code and the OWA.l() and OWA.ln() calls in the reporting JavaScript. Also writes conf/strings/script-keys.php, the keys the JavaScript uses, and reports calls whose text is not a literal.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--check` | A switch. |  | Report whether the catalogue and the key list are current, and write nothing. |

### tables-cleanup

Reports the tables under OWA's prefix that this version does not use, such as a retired 1.x table, a removed module's, or the cube of a Property that no longer exists; with --drop, drops them. Leaves the cubes of Properties that exist, archived or not, and the 1.x tracking tables to cmd=v1-drop. Refused while updates are pending.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--drop` | A switch. |  | Drop the tables. |

### tracker-ingest-provision

Creates the tracker-ingest queue and its dead-letter queue, or confirms they exist.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

```bash
php cli.php cmd=tracker-ingest-provision
```

Takes no arguments.

### tracker-ingest-replay

Sends the tracker-ingest dead letters that decode back to the intake, and deletes those older than raw_retention_months. Runs on the scheduler daily as replay-tracker-ingest.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--scheduled` | A switch. |  | Set by the scheduler. Replays only dead letters not replayed before. |

### v1-drop

Reports the 1.x tracking tables and what they hold; with --drop, drops them. Refused until the 1.x history migration has run.

Requires the `edit_modules` capability.

Runs on server roles: `full`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--drop` | A switch. |  | Drop the tables. |

### version-info

Prints what this code is as JSON: its version, what it needs of a server, each module's schema and every schema update, with whether its rollback restores what it changed. Runs without OWA booted.

Runs on server roles: `full`, `collector`, `api`.

| Argument | Value | Default | Description |
|---|---|---|---|
| `--file=<path>` | Text. |  | Write it to this file instead of printing it. A .php file, such as the release.php a release ships with, starts with a line that exits when a web server runs it. |

<!-- END GENERATED: cli -->

## Changes from 1.x

| 1.x command | In 2.0 |
|---|---|
| `install` | `core-install`, which takes `user_id`, `email_address` and `domain` as `install` did. The admin's password is generated and printed once, or read with `--password-stdin`; `password=` is refused. `cmd=install` runs nothing and says "cmd=install is now cmd=core-install." |
| `install-module` | `activate`. `cmd=install-module` runs nothing and says "cmd=install-module is now cmd=activate." |
