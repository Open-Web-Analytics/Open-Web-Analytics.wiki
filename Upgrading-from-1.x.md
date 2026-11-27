> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For updating within 1.x, see [[Updating]].

OWA 2.0 stores tracking data differently from 1.x. 1.x kept a star schema: a fact table per kind of event (`owa_request`, `owa_session`, `owa_click`, …) joined to dimension tables. 2.0 writes every event to one table, `owa_event_raw`, and reports from a reporting cube per Property built from it. Upgrading a 1.x installation includes a **one-time migration** that reads 1.x's history and writes it into the 2.0 tables.

This page covers what the migration does, how long it takes, what it needs from your database server, and what is different in 2.0 once it has run.

> **Migrate only the history you intend to keep in 2.0.**
>
> 2.0 needs roughly **twice the disk space per event** that 1.x did (see [Storage](#storage)), and the migration's running time grows with every row it reads. History migrated and then dropped by a retention window still costs both.
>
> Decide your [retention window](#retention) first, and migrate to match it: if you will keep two years, run `cmd=core-update-schema since=2years`, not `--all`. Rows older than the cutoff are not lost by the upgrade. They stay in 1.x's tables until you drop them.

## Before you start

| Requirement | Why |
|---|---|
| **The last 1.x release (1.14) is installed and its updates have run** | 2.0's update chain starts at the 1.14 schema. An older installation is refused before anything is applied. |
| **The server meets 2.0's requirements** | PHP 8.2, and MySQL 8.0.21 or MariaDB 10.11. See [[Technical Requirements\|v2-Technical-Requirements]]. |
| **Queueing is off on 1.x, and its queue is empty** | Beacons waiting in 1.x's file queue are in a format 2.0 does not read. If 1.x queues beacons (`OWA_QUEUE_EVENTS` in `owa-config.php`), turn it off, then run `php cli.php cmd=processEventQueue` on 1.x until the queue is empty, and only then deploy 2.0. Lines still in 1.x's queue when the update runs are moved to an archive file in 1.x's queue directory (`owa-data/logs/`, or `OWA_ASYNC_LOG_DIR`), `update062-v1-queue-<date>-<time>.txt`, which the update names; they are not ingested. |
| **A database backup** | The migration never writes to 1.x's tables, but it adds a large amount of data. |
| **Free disk space on the database server** | See [Storage](#storage). |
| **Command-line access** | The migration runs only from the CLI. |
| **The scheduler's cron entry** | Reports are built by a scheduled job. See [[Scheduled Jobs\|v2-Scheduled-Jobs]]. |

Failed events in `owa_queue_item` are not a reason to wait. They are retries whose 1.x handlers had already failed. The upgrade says how many there are and drops the table.

## Running the upgrade

Deploy the 2.0 code (see [[Updating|v2-Updating]]), then run the update from the installation directory straight away. Admin and report screens send you to the updates screen until it has completed.

**Tracking requests that arrive between the deploy and the end of the update's first step are dropped.** 2.0 writes each event to `owa_event_raw`, which that step creates, and a request it cannot store is not kept to retry. The step takes seconds, so keep the window short: run `cmd=core-update-schema` straight after the code is in place. Queueing on 1.x does not cover the window, since 2.0 does not read 1.x's queue.

### owa-config.php

2.0 reads only constants from `owa-config.php`. A file with a 1.x `$this->set()` or `$this->addCapabilityToRole()` is not read, and every request is refused until it is changed: screens and REST answer 503, `cli.php` exits 1, and **`log.php` drops every beacon**. Change the file as soon as the 2.0 code is in place:

1. Run `php cli.php cmd=core-update-schema`. With such a file it stops before applying anything and prints each line and the constant that replaces it, such as `owa-config.php line 12: $this->set( 'base', 'mailer-host', … ). Replace it with define( 'OWA_MAILER_HOST', … );`.
2. Replace each line it names. Put every role grant in one `OWA_ROLE_CAPABILITIES`, which the output writes out, and leave `view_reports_ecommerce` out of it: 2.0 has no such capability, and `view_reports` covers the e-commerce reports.
3. Run `cmd=core-update-schema` again.

See [[Configuration|v2-Configuration#a-file-that-uses-this]] and [[User Permissions|v2-User-Permissions#changing-roles-and-capabilities]].

### Choosing how much history to migrate

```bash
php cli.php cmd=core-update-schema --all              # everything
php cli.php cmd=core-update-schema since=2years       # newer than a cutoff
php cli.php cmd=core-update-schema since=20240101
```

`since=` takes a date (`yyyymmdd`) or a period back from today, such as `2years`, `18m` or `90days`. Run without either, the update prints the volume of 1.x data per site and year and stops. Use those figures, and the retention window you plan to keep, to choose a cutoff. Rows older than the cutoff are not migrated; they stay in 1.x's tables until those are dropped.

When the update needs something from you, it ends with **`Updates paused: one needs …`**. Nothing has failed. Do what the message says and run `cmd=core-update-schema` again.

### What happens, in order

| Step | What it does |
|---|---|
| Page views | `owa_request` rows become `page_view` events. The earliest page view of each session also writes `session_start`, and `first_visit` when it is the visitor's first session. |
| Clicks | `owa_click` rows become `click` events. |
| Actions | `owa_action_fact` rows become custom events named after the action. See [Actions](#actions). |
| Purchases | `owa_commerce_transaction_fact` rows become `purchase` events, with their line items. |
| Visitor store | Each visitor's acquisition (how they first arrived), from their first session. This step reads all of a site's history, whatever the cutoff. |
| Goal completions | For each session 1.x recorded as completing a goal, a goal event named by its definition, copied from the first migrated event of that session that meets it, with the session's 1.x goal value as its `value`. |
| Reconciliation | Checks, per site and day, that every 1.x row was either written or refused for a stated reason, with revenue and visitors to match. Until it holds, the update stays pending and the next run writes what is missing. |
| Last-touch backfill | Each returning session's prior non-direct touch, which the attributed-source reports read. |
| Goal event names | Renames each goal event definition whose name is not an event name. See [Goals](#goals). |

Only sites that still exist are migrated. Rows belonging to a site that has been deleted are left in 1.x's tables.

**Not migrated:** domstream recordings (`owa_domstream`), feed requests (`owa_feed_request`) and ad impressions (`owa_impression`). 2.0 records page interactions in a different format. These rows stay in their tables until those are dropped.

**The migration is resumable.** It works in batches and records its position after each one. An interrupted run continues where it stopped, a finished site is not read again, and a later run must use the same cutoff. To watch progress from another terminal:

```sql
SELECT source, site_id, rows_read, rows_written, rows_refused, completed_at
FROM owa_migration_progress;
```

### Rows that are refused

A 1.x row that cannot identify a visitor, a session, a time or a day is not migrated. Refusals are counted by reason in the update's output and in the reconciliation:

| Reason | The 1.x row has no… |
|---|---|
| `no_visitor` | visitor id |
| `no_session` | session id |
| `no_timestamp` | timestamp |
| `no_day` | valid `yyyymmdd` |
| `no_name` | action name (actions only) |
| `not_stored` | event 2.0 can store. Not expected: report any count here as a bug |

Old 1.x trackers recorded some clicks with no visitor or session id at all, so a large `no_visitor` count on clicks from early years is expected.

Ids from before 1.x moved to 64-bit ids in January 2012 are 32-bit, and about half of them are negative. They are migrated as they are.

The goal completions step counts `goal_not_located` for a completion it cannot place: no migrated event of the session meets the goal event, because the goal was deleted or its condition changed. Nothing is marked for it.

## After the upgrade: building the reports

2.0's reports read from a cube per Property, and **the cube is built by the scheduler, not by the upgrade**. Until it is built, report screens say so.

The scheduled `rebuild-cube` job creates the cube on its first run and builds it back to the Property's first day of data. That first build covers all migrated history and takes much longer than the routine runs that follow. To build it straight away rather than wait for the job:

```bash
php cli.php cmd=cube-rebuild
```

It can be run again at any time; rebuilding a partition twice gives the same result. See [[Reporting Cubes|v2-Reporting-Cubes]].

Replace any 1.x cron lines with the single `schedule-run` entry. See [[Scheduled Jobs|v2-Scheduled-Jobs#remove-old-standalone-cron-lines]].

## Dropping the 1.x tables

Optional, and never done by the upgrade. Until 1.x's tables are dropped, putting the 1.14 code back gives a working 1.x installation.

```bash
php cli.php cmd=v1-drop          # lists what would be dropped and what it holds
php cli.php cmd=v1-drop --drop   # drops it
```

`v1-drop` is refused until the migration has run. Rows older than the migration's cutoff, and everything that is not migrated, exist only in those tables, so dropping them deletes that history.

## What is different in 2.0

This section covers what the upgrade changes in an existing installation. For an overview of 2.0 as a whole, see [[Changes from 1.x|v2-Changes-from-1.x]].

### Reports

| | 1.x | 2.0 |
|---|---|---|
| What a report covers | One site | A Property and every Profile in it. The **Profile Name** and **Profile ID** dimensions break a report out by Profile. |
| When data appears | At request time | After the next cube build, every few minutes. See [[Reporting Cubes\|v2-Reporting-Cubes]]. |
| Saved custom reports | 1.x metric and dimension names | Rewritten to 2.0's names during the update, each change printed per report. The original definition is kept in the report's `v1_definition`. A report that still does not validate is left as it was and named in the output. |
| Funnels from before 1.13 | Steps inside a Profile's goals | Funnel visualizations on the Profile's Property, shared and owned by the first administrator |
| Funnel steps | A page, or a goal | An event, with optional conditions. A page step becomes a `page_view` with a **Page path** condition, a goal step a copy of its definition's trigger and conditions. The update names any step it cannot convert. |
| Custom reports and funnels | Seen from every site | Each belongs to one Property: a 1.x funnel to its Profile's Property, any other to the one Property its creator can see, else the first Property. The update prints each. |
| Predefined periods | Included `last_half_hour`, `last_hour`, `last_24_hours`, `time_range`, `same_day_last_week`, `same_week_last_year` and `same_month_last_year` | None of these. A report link naming one of the last three opens on the default period; any other request naming one is refused. See [[Reports\|v2-Reports#choosing-the-date-range]]. |

These 1.x reports have no 2.0 equivalent: **Products**, **Product SKUs**, **Product Categories**, **Visits To Purchase**, **Days To Purchase**, **Feeds**, **Domains**, **Visitor Recency**, **Visitor Age**, **Inbound Link Text**, **Ad Types** and **Attribution History**. **Action Tracking** and **Action Groups** are replaced by **Events**. For the 2.0 report set, see [[Reports|v2-Reports]].

**Domains** and the **Resolve Host Names** setting (`resolve_hosts`) are gone because 2.0 does not look up or store the visitor's network host. The update drops the column that held it.

### Actions

A 1.x action becomes a custom event named after the action: lowercased, with each run of other characters turned into one underscore, such as `Signup Form Submit` → `signup_form_submit`. A name that would not start with a letter, or that is already an event OWA collects, gets `action_` in front. When the name changed, the original is kept in the event's `action_name` property. The action's group and label become the `group` and `label` properties, and its numeric value the `value` property. To report on them, register them as [[custom dimensions|v2-Custom-Dimensions]].

### Goals

Goals are set on **Settings → Property → Goal event definitions**. A definition's match is a **goal event**: a row of its own, named by the definition. The **Goals** report lists goal events and their value by definition. A migrated definition counts once per session, as 1.x did; a new one counts every matching event unless set otherwise. See [[Event Properties|v2-Event-Properties#goal-events]].

**A definition's name is the event name its goal events carry**: a letter, then up to 39 letters, digits and underscores. The update renames each definition whose name does not fit. Each run of other characters becomes one underscore, a name that does not start with a letter gets `goal_` in front, and a name already used in the Property or by an event OWA collects gets a number on the end. The update prints each rename, such as `Goal event "Contact form" is now Contact_form.`, and keeps the old names in the `goal_event_names_before_075` setting.

The update also changes goal definitions:

| 1.x | 2.0 |
|---|---|
| Goal groups | Removed |
| Start conditions | Removed. Where a visitor begins a path is a funnel's question. |
| A condition on a property 2.0 cannot match, such as `page_type` | The definition is switched off and named in the update's output. Rewrite its condition and switch it back on. |

### Settings

| | 1.x | 2.0 |
|---|---|---|
| Install-wide settings screen | **Main Configuration** | **Settings → Server configuration → General** |
| How long data is kept | A `keep` value for `rotate-partitions` in `OWA_SCHEDULED_JOBS`, in `owa-config.php` | **Data retention** screens. See [Retention](#retention). |
| **e-commerce Reporting** (`enableEcommerceReporting`) | Per Profile | Per Property. The update turns it on for each Property where any Profile had it on. |
| **Resolve Host Names** (`resolve_hosts`) | A setting | Removed |
| **Default Page** (`default_page`) | Per Profile | Removed. `/store/index.html` and `/store` are one page on every site, by an install-wide list of directory index names (`directory_index_pages`). A Profile's own default page name is added to the list. |
| Queueing incoming beacons | `OWA_QUEUE_EVENTS` | `OWA_QUEUE_TRACKING_EVENTS`. `OWA_QUEUE_EVENTS` is still read while it is not set. |
| A logging server that reads no stored settings | `OWA_USE_STATIC_CONFIG_ONLY` | `OWA_SERVER_ROLE` set to `collector`. The 1.x constant is still read. See [[Server Roles\|v2-Server-Roles]]. |
| Turning the scheduler off | `OWA_SCHEDULER_ENABLED` set to `false` | Not read. The scheduler runs on a server whose role is `full` or `worker`; remove the `schedule-run` cron line to stop it. See [[Scheduled Jobs\|v2-Scheduled-Jobs#turning-the-whole-scheduler-off]]. |
| A config-only setting, such as the mailer or the error log path | `$this->set()` in `owa-config.php` | Its constant, such as `OWA_MAILER_HOST` or `OWA_ERROR_LOG_FILE`. See [owa-config.php](#owa-configphp). |
| Adding capabilities to a role | `$this->addCapabilityToRole()` in `owa-config.php` | `OWA_ROLE_CAPABILITIES`. A role that does not exist is refused; none can be created or have a capability taken away. |
| **Ecommerce** reports | `view_reports_ecommerce` | `view_reports`. A grant that still names it is ignored, with a notice. |
| 1.x debug switches | `OWA_ERROR_HANDLER`, `OWA_LOG_PHP_ERRORS` | `OWA_DEBUG`. `cmd=server-check` names the old ones. |
| **Log Requests From Known Robots** (`log_robots`) | A setting | Removed. Each request gets a spam score, and one whose score reaches **Spam Threshold** is not recorded. Off: 2.0 blocks the same robots. On: the update leaves **Spam Threshold** blank, which blocks nothing. See [[Spam Detection\|v2-Spam-Detection]]. |

Every setting is listed on [[Settings|v2-Settings]].

### Tracking tag

Each Profile has a tracking bundle that carries its tag settings. Tags copied from 1.x keep working, but they load the generic tracker and do not read the Profile's bundle or its tag settings. See [[Tracking Tag|v2-Tracking-Tag#tags-from-1x]].

### Commands

These 1.x commands are not in 2.0: `processEventQueue`, `flush-processed-events`, `flush-cache`, `clear-field-values`, `rederive-dimension-ids`, `backfill-visitor-acquisition`, `repair-geo-encoding` and `update-document`. Run `processEventQueue` on 1.x before the upgrade.

A command now exits 1 when it fails and 2 when its command line is wrong, and refuses an argument it does not take. A cron line or script that passes one stops working until the argument is removed. For the 2.0 commands and exit codes, see [[Command Line Interface|v2-Command-Line-Interface]].

### Signing in and the REST API

The REST API accepts **application passwords**, sent in the `Authorization` header. A request that carries a 1.x API key or request signature is refused with a 401. See [[Application Passwords|v2-Application-Passwords]].

A sign-in ends one to two days after its last request. Signing out, or changing or resetting a password, ends every session of that user, on every device. Every user signs in again once after the upgrade.

### How the numbers compare

| Measure | Compared with 1.x |
|---|---|
| Page views | The same. |
| Ecommerce: transactions, revenue, tax, shipping | The same. |
| Sessions | The same or higher. 1.x lost the session row for some sessions while keeping their page views; 2.0 gives each of those a session start. A session made only of actions or clicks also counts. |
| New and returning visitors | Recomputed: a visitor's first session is their first visit. 1.x's own new-visitor flag and prior-session count were recorded differently by different tracker versions, and some versions did not record them at all. |
| Pages | **Pages** groups by path and query string. 1.x also split each page by its title and page type. |
| Page types | A page's 1.x page type becomes its content group, which **Page Types** groups by. |
| Text values | 1.x stored page titles, URLs, campaign names and the like HTML-escaped, as `Caf&eacute;`. They are migrated as the text they were, so a title from 1.x and the same title recorded by 2.0 are one value. |
| Goal events | The same for migrated definitions, which count once per session as 1.x did. |
| Sources | Classified from each session's referrer and campaign parameters by 2.0's rules, which name the referring host where 1.x often recorded none. See [[Channels and Attribution\|v2-Channels-and-Attribution]]. |

## Timing

The time grows with the amount of history. As a rough guide, on a small database server:

| Stage | Rough rate |
|---|---|
| `cmd=core-update-schema` (the whole migration) | **about 4 minutes per 100,000 1.x page views and clicks** |
| First cube build | **about 1.5–3 minutes per 100,000 2.0 events** |

2.0 writes roughly 1.9 events for each 1.x page view, because each session's first page view also writes its `session_start` (and `first_visit` when the visitor is new). Clicks, actions and purchases are one event each.

Within the update, the page view and click steps take most of the time, followed by reconciliation and the last-touch backfill. The visitor store and goal steps are short.

The upper end of the cube-build rate applies when the database server does not have the memory to hold the event table; see [Memory](#memory).

The surest estimate is a rehearsal on a copy of your data; see [Rehearsing on a copy](#rehearsing-on-a-copy).

## Memory

**PHP:** the migration reads and writes in batches of 500 rows, so its memory does not grow with the amount of history. Expect a peak of roughly 150–200 MB for the CLI process.

**The database server matters more.** The migration writes `owa_event_raw`, and two later stages read it back: reconciliation, and the first cube build. When `owa_event_raw` fits in the InnoDB buffer pool those reads come from memory. When it is larger than `innodb_buffer_pool_size`, they become random disk reads, and those stages run **two to three times slower per row**.

To compare the two:

```sql
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';

SELECT ROUND((data_length + index_length) / 1048576) AS mb
FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'owa_event_raw';
```

If the table will be much larger than the buffer pool, you can:

- **Accept the longer run.** The migration is a one-time job and is correct either way.
- **Give the database server more memory for the upgrade**, then raise the buffer pool. On a managed database this usually means a larger instance class, which may need a restart.

Do not raise the buffer pool on a server that is already short of free memory. A server that starts swapping is slower than one reading from disk, and on a shared server every database on it slows down.

## Storage

**2.0 stores every event twice**: once in `owa_event_raw`, the record of what was tracked, and once in its Property's cube, the copy the reports read, with each session's values worked out and stamped on every row. 1.x stored a page view once, as a row in `owa_request` plus its share of `owa_session`.

| | Rough size, relative to 1.x's tracking tables* |
|---|---|
| 2.0's tables after the migration and the first cube build (`owa_event_raw`, the cubes, the visitor store) | **about 2×** |
| **During** the migration and until you drop 1.x's tables (both copies are held) | **about 3×** |
| **After** dropping 1.x's tables (`cmd=v1-drop --drop`) | **about 2×** |
| New traffic after the upgrade, per event | **about 2×** what 1.x needed |

\* 1.x's tracking tables excluding `owa_domstream`, whose recordings are not migrated.

Have **at least 3× the size of 1.x's tracking tables free** before starting. The margin over 2× is for temporary space while the cube is built and, when binary logging is on, the binary logs written during the bulk insert. Free space returns when you drop 1.x's tables. To see their size:

```sql
SELECT ROUND(SUM(data_length + index_length) / 1048576) AS mb
FROM information_schema.tables
WHERE table_schema = DATABASE()
  AND table_name IN ('owa_request', 'owa_session', 'owa_click', 'owa_action_fact',
                     'owa_commerce_transaction_fact', 'owa_commerce_line_item_fact',
                     'owa_visitor');
```

A full disk stops every database on the server, not only OWA's. On a managed database, space freed by dropping tables can take an hour or so to show in the free-storage figure.

## Retention

2.0 keeps everything by default. **Nothing is deleted unless you ask for it.** Two settings decide how long data is kept, both for users with the `edit_settings` capability:

| Window | Where | Blank means | Covers |
|---|---|---|---|
| **Keep event data (months)** | **Settings → Server configuration → Data retention** | keep everything | `owa_event_raw`, the record of every tracked event |
| **Keep reporting data (months)** | The same screen for the install's default, and **Settings → Property → Data retention** for each Property | the same as event data | that Property's reporting cube |

A Property's reporting window can be shorter than the event-data window, never longer: reports are built from event data, so they cannot reach further back than it does.


**Changes take effect at the next daily maintenance run** (`rotate-partitions`), which drops whole partitions outside each window. A partition goes only once all of it is outside the window. Partitions hold a month or less; on each run, months older than `partition_detail_months` (36 by default) are merged into blocks of whole years. Dropping a partition takes milliseconds however much data it holds.

What each change does:

| Change | Effect | |
|---|---|---|
| Event data shorter | Older event data is deleted at the next run | **Cannot be undone.** Saving asks first, says what will go and when, and changing it back before that run keeps everything. |
| Event data longer | Nothing more is deleted; nothing deleted comes back | |
| Reporting data shorter | Reports stop showing older months at the next run | The event data is kept |
| Reporting data longer | The newly covered months are rebuilt from event data in the background | Saving says roughly how long the rebuild takes |

The visitor store, which recognises returning visitors and records how they first arrived, is not governed by these windows. A visitor not seen for 14 months, longer than any browser keeps a cookie, is deleted once no event of theirs is left.

To see what the windows would do before changing them, or to delete sooner than the next run:

```bash
php cli.php cmd=partition-rotate --dry-run                          # what the saved windows do now
php cli.php cmd=partition-rotate --dry-run raw-months=24            # what a 24-month event window would do
php cli.php cmd=partition-drop older-than=2years --dry-run          # a one-off prune, previewed
php cli.php cmd=partition-drop older-than=2years only=raw           # event data only
php cli.php cmd=partition-drop older-than=12months property=<id>    # one Property's reporting data only
```

`partition-drop` is a manual prune and is not bound by the settings. Reporting months whose event data has been pruned are kept as they are rather than rebuilt empty.

**Migrate to match the window you will set.** The settings screens open once the upgrade has finished, so set a window straight after it. A migration with `since=2years` followed by a 24-month event window keeps 2.0's tables at their steady-state size from the start. A migration with `--all` followed by the same window writes the older history, then deletes it at the next run.

See [[Partitioning|v2-Partitioning]] for how partitions are kept and merged.

## Rehearsing on a copy

For a large installation, or one whose database server is shared, a rehearsal on a copy of the data gives exact timings and lets you check the reports before the real upgrade.

1. **Check free space.** The copy needs about 3× the size of 1.x's tracking tables (see [Storage](#storage)), on top of the real installation's.
2. **Copy 1.x's OWA tables** into a scratch database on the same server version, for example with `mysqldump --single-transaction` piped into `mysql`.
3. **Check out the 2.0 code in a separate directory** with its own `owa-config.php` pointing at the scratch database.
4. **Run the upgrade there**, timed, with the cutoff you plan to use: for example `time php cli.php cmd=core-update-schema since=2years`.
5. **Build the cube**: `php cli.php cmd=cube-rebuild`.
6. **Compare a few report ranges** with the live 1.x installation's.
7. **Drop the scratch database** and remove the checkout.

The copy runs on the same database server as the live data, so schedule it when the server is quiet.
