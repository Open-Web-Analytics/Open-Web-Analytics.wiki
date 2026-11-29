> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Troubleshooting]].

Work through the section that matches the problem before filing an issue. Most checks start with one of these:

```bash
php cli.php cmd=instance-info     # the whole installation, in one pass
php cli.php cmd=schedule-status   # the scheduler and every job
```

The **System health** screen (**Settings → Server configuration → System health**) shows the same, with each Profile's tracking bundle.

## Installation

| Symptom | Cause and fix |
|---|---|
| The wizard lists checks with a ✗ | Each failed check carries its fix. The checks are on [[Technical Requirements\|v2-Technical-Requirements#what-the-install-wizard-checks]] |
| **Dependencies** missing | A Git checkout, or GitHub's "Source code" archive, has no `vendor/`. Run `composer install`, or use the release package |
| **Built assets** missing | Run `npm ci` then `npm run build`, or use the release package |
| **Configuration file** "cannot be created" | PHP cannot write to OWA's directory. Make it writable, or copy `owa-config-dist.php` to `owa-config.php` and fill it in |
| **Database connection** failed | `owa-config.php` exists and its details do not connect. Correct them in the file, then reload |
| "Could not connect to the database." | The details typed on **Configuration Settings** do not connect. Check the host, port, user and password, and that the server accepts connections from this host |
| "This database server is MySQL … OWA needs MySQL 8.0.21 or later …" | Upgrade the database server. See [[Technical Requirements\|v2-Technical-Requirements#database-server]] |
| "The server refused to create the database: …" | The user cannot create databases. Create it yourself as the message shows, then choose **Use an existing database for this install** |
| "The database schema could not be installed. See the error log." | Read the error log (below). The user needs permission to create and alter tables |
| "The install did not complete, and nothing was saved. Check the error log, then submit this form again." | The admin user, first site and settings were rolled back. Fix what the log names and submit again |
| `install.php` sends you to OWA's front page | The install is complete. To start again, see [[Installation\|v2-Installation#re-installing]] |
| A blank page or HTTP 500 | PHP failed before OWA could report anything. Read the web server's PHP error log |

## Nothing is being recorded

Check each stage in order. The **Tracking tag** tab of the Profile (**Settings → Profiles →** the Profile) shows when its last event arrived: **Last received** *time ago*, or **None received yet.**

### 1. The tag and the bundle

Open a tracked page with the browser's network inspector.

| What you see | Cause and fix |
|---|---|
| No request for `public/tracker/<site id>.js` or `owa.tracker.js` | The tag is not on the page. View the page source and search for `owa_cmds` |
| `public/tracker/<site id>.js` answers **404** | The Profile's bundle is not published. See below |
| The bundle loads; no request to `log.php` | The browser was refused, or a script error stopped the tracker. See step 2 |

**A bundle answers 404 when:**

| Cause | Fix |
|---|---|
| The bundle could not be written when the Profile was created or saved (no tracker build manifest, or `public/tracker/` not writable), and the queued publish has not run | Fix the cause, then `php cli.php cmd=publish-trackers`, or **Save and republish** on the Profile's **Tracking tag** tab |
| The code was replaced with a fresh release package and `public/tracker/` was not carried across | `php cli.php cmd=publish-trackers`. See [[Updating\|v2-Updating]] |
| The tracker has not been built. The **Tracker** row reads **Not published: the tracker has not been built on this installation.** | `npm run build` on a Git checkout, then `cmd=publish-trackers` |
| `public/tracker/` is not writable by the user that publishes | Make it writable by the web server user and the cron user. `cmd=publish-trackers` reports each bundle it could not write |
| The web server does not serve `public/` | See [[Technical Requirements\|v2-Technical-Requirements#web-server]] |
| `OWA_ASSETS_URL` points at a CDN or host that does not have `public/tracker/` | Make the server that publishes bundles the CDN's origin, or share `public/tracker/` with it |

The **Tracker** row reads **Waiting to publish.** while the file is missing or out of date. See [[Tracking Tag|v2-Tracking-Tag#status]].

### 2. The browser

The tracker sends nothing, and makes no request to `log.php`, when the browser reports one of these:

| Signal | What to do |
|---|---|
| Do Not Track, or Global Privacy Control | Expected. **Honor Privacy Signals** (`tracker_honor_privacy_signals`) on the Profile's **Tracking tag** tab turns it off. Test from a browser that sends neither |
| `navigator.webdriver` is `true`: Playwright, Puppeteer, Selenium and other automation | Expected. The console shows "OWA: not tracking. navigator.webdriver is true …". To record your own automated tests, set `window.owa_track_automated_browsers = true` before the tracker loads |

See [[Javascript Tracker|v2-Javascript-Tracker#browsers-that-are-not-tracked]].

**Consent.** A consent manager that holds the tag back until the visitor agrees means nothing is sent until then. `setConsentState` records the state on each event; it does not stop or start sending.

Content blockers and some browsers' tracking protection block analytics scripts and beacons. Test with them off.

To see what the tracker does, queue `setDebug` in the tag, or set `OWA_DEBUG` and republish (see [Debug logging](#debug-logging)):

```javascript
owa_cmds.push(['setDebug', true]);
```

### 3. The request to `log.php`

| Response | Meaning |
|---|---|
| `200` with a 1×1 GIF | Normal for a `GET` beacon |
| `302` to `blank.php` | Normal for a `POST` beacon |
| `404` | The tracking URL is wrong: `OWA_TRACKING_URL`, or the public URL the bundle was published with. Republish after changing either |
| `500` | OWA did not start. Read the error log |

**A `200` or `302` does not mean the event was stored.** `log.php` answers before OWA starts. Whether the event was stored shows only in the database and the error log.

### 4. On the server

An event that reached `log.php` is not stored when:

| Cause | How to tell | Fix |
|---|---|---|
| `owa-config.php` uses `$this` | PHP's error log has `OWA: owa-config.php is not read: it uses $this …` | Replace each line it names with its constant. See [[Configuration\|v2-Configuration#a-file-that-uses-this]] |
| The tag's site id is not a Profile of this installation | With `OWA_DEBUG` on, the log has `Not logging event: site id "…" is not registered on this installation.` | Copy the tag again from the Profile's **Tracking tag** tab. Look for a site id cut short by a CMS field |
| The visitor's IP address is in **Excluded IP Addresses** (`excluded_ips`) | With `OWA_DEBUG` on: `Not logging event. IP address found in exclusion list.` | Remove it, at the install or Profile level |
| The request's spam score reached **Spam Threshold** | The **System health** screen's **Blocked as spam** finding counts blocks by rule | See [[Spam Detection\|v2-Spam-Detection]] |
| Beacons are queued (`OWA_QUEUE_TRACKING_EVENTS`, or a collector) and nothing drains the queue | `cmd=instance-info`, **Tracker ingest** | The `drain-tracker-ingest` job runs on servers whose role runs the scheduler. Check the cron entry there. See [[Server Roles\|v2-Server-Roles#the-tracking-queue]] |

If the database could not be reached, the beacon is queued and retried a minute later by `drain-tracker-ingest`.

To confirm events are stored, ask the raw table:

```sql
SELECT event_type, COUNT(*) FROM owa_event_raw
 WHERE site_id = '<site id>' AND yyyymmdd = 20261118
 GROUP BY event_type;
```

### 5. Stored, but not in the reports

Reports read the Property's reporting cube, which **only the scheduler builds**. Until the first build after data arrives, reports show **No reporting data yet.**, or **Reports need the job scheduler.** when the scheduler is not running.

1. `php cli.php cmd=schedule-status`. If the dispatcher has never run, add the cron entry it prints.
2. `php cli.php cmd=cube-rebuild` to build at once.
3. Check you are reporting on the right Property, and a date range that includes the events.

See [[Reporting Cubes|v2-Reporting-Cubes#troubleshooting]].

### Hour, Minute and Date + Hour show only (not set)

The database server's time zone tables are not loaded. **System Health** shows **Database time zones** under **Installation**. Load them on the database server with `mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root mysql`, or on a managed database ask the hosting provider to load them. The reports show the hours at once: nothing is rebuilt. See [[Technical Requirements|v2-Technical-Requirements#time-zone-tables]].

## Scheduled jobs

| Symptom | Cause and fix |
|---|---|
| **OWA's Job Scheduler is not running.** on every admin screen | No job has ever run: the cron entry is missing. Add `* * * * * cd /path/to/owa && php cli.php cmd=schedule-run` to the crontab of the user that owns the OWA files |
| **OWA's Job Scheduler may have stopped.** | The scheduler ran once and has been silent since. Check the cron entry still exists and its user can run `cli.php` |
| A job does not run | `php cli.php cmd=schedule-status` names the first cause that applies, such as pending schema updates, a schedule that cannot be read, a lock left by a run that died, or the job's last failure |
| "Schema updates are pending: running only core-update. Apply them with cmd=core-update-schema." | Run `php cli.php cmd=core-update-schema`. See [[Updating\|v2-Updating]] |
| `schedule-run` is refused, naming the roles it runs under | The server's role is `collector` or `api`, which do not run the scheduler. Run it on the `full` server. See [[Server Roles\|v2-Server-Roles]] |
| Jobs fail writing files | The cron user cannot write `owa-data/logs/`, `owa-data/queue/` or `public/tracker/`. Give it the same access as the web server user to `logs/` and `public/tracker/`, and make it the owner of `queue/` |
| **Queue directory not private** under **Tracker ingest** on **System health** | Someone other than the owner of OWA's files can write `owa-data/queue/` or a directory above it. Remove group and other write: `chmod go-w`. The web server needs only the inbox, `owa-data/logs/incoming-tracking-events/`. See [[File System Permissions\|v2-File-System-Permissions#the-data-directory]] |
| **Batch set aside** or **Batch not removed** under **Tracker ingest** on **System health** | The drain ingested a batch of the file queue and could not archive or delete it: the cron user cannot write the queue's `archive/` or `processing/`, or the disk is full. Fix that, then delete the batch the finding names. See [[Server Roles\|v2-Server-Roles#the-tracking-queue]] |

See [[Scheduled Jobs|v2-Scheduled-Jobs]].

## Admin screens

| Symptom | Cause and fix |
|---|---|
| Every admin screen opens **Open Web Analytics Updater** | An update is pending, possibly only a new tracker build. Run `php cli.php cmd=core-update-schema`, or **Apply updates** |
| HTTP 503 on every request, and `owa-config.php is not read: it uses $this` in PHP's error log and from any `cli.php` command | `owa-config.php` still has a `$this->set()` or `$this->addCapabilityToRole()`. The message names each line and the constant that replaces it. See [[Configuration\|v2-Configuration#a-file-that-uses-this]] |
| HTTP 503 on every request, `OWA_ROLE_CAPABILITIES names the role …, which does not exist` in the error log | `OWA_ROLE_CAPABILITIES` names a role OWA does not have. See [[User Permissions\|v2-User-Permissions#changing-roles-and-capabilities]] |
| HTTP 503 on every request, otherwise | A setting the server's role needs is missing from `owa-config.php`, or `OWA_SERVER_ROLE` names no role. The error log names the cause; `php cli.php cmd=server-check` too. See [[Server Roles\|v2-Server-Roles#what-a-server-refuses]] |
| HTTP 404 on `index.php` | The server's role does not serve the admin screens, such as a collector |
| HTTP 503, "OWA is updating" | An automatic update is being installed. It usually takes a minute or two. When the page says the update may be stuck, see [[Automatic Updates\|v2-Automatic-Updates#failures-and-recovery]] |
| `cli.php` commands answer "OWA is installing an update; try again in a minute." | The same. `php cli.php cmd=core-update-status` is refused too until it finishes |

## Debug logging

### The error log

OWA writes one log file:

```
<data directory>/logs/errors_<hash>.txt
```

The data directory is `owa-data/` in OWA's directory unless `OWA_DATA_DIR` moves it. The hash is worked out from the database user and password, so **a new file starts when either changes**. To list them:

```bash
ls -lt /path/to/owa/owa-data/logs/errors_*.txt
```

To write the log elsewhere, set it in `owa-config.php`:

```php
define( 'OWA_ERROR_LOG_FILE', '/var/log/owa/owa.log' );
```

Notices and errors are written by default. Commands run from `cli.php` also print them. The web server user and the cron user both write the file. It must be writable by both; `cmd=instance-info` checks it.

### Turning debug on

```php
define( 'OWA_DEBUG', true );
```

in `owa-config.php`:

- writes debug lines to the log as well, including why a tracking event was not stored;
- sends PHP's own errors to the log, and turns on PHP's `display_errors`, so warnings can appear in pages and API responses;
- adds `setDebug` to each tracking bundle, so the tracker logs to the browser console. Run `php cli.php cmd=publish-trackers` after setting it, and again after removing it.

The log grows quickly under debug. Turn it off when you are done.

## Filing an issue

See [[Support|v2-Support]]. Include the output of `php cli.php cmd=instance-info`, the relevant lines of the error log, and the steps that reproduce the problem.
