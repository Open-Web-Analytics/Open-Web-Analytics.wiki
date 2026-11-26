> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Keeping An Install Healthy|Keeping-An-Install-Healthy]].

What 2.0 keeps, what it deletes and when, and the reference data that goes stale unless it is refreshed. **By default nothing tracked is ever deleted.**

## Check an install

```bash
php cli.php cmd=instance-info
```

One read-only report: environment, modules, schema, scheduler, partitioned tables, the retention window, the age of the user-agent patterns and GeoIP database, the tracker-ingest queue and settings. Each line is marked ok, warn or fail, with what to do. `strict=1` exits non-zero on a fail, for monitoring. See [[Command Line Interface|v2-Command-Line-Interface#instance-info]].

**Settings → Server configuration → System health** shows the same picture on screen. Its **Data** section gives the number of Organizations, Properties and Profiles, the size of `owa_event_raw`, the oldest partition holding data, the retention window, how many recent months keep fine partitions, and whether `rotate-partitions` is running.

## The retention windows

| Setting | Label | Where | Blank means | Covers |
|---|---|---|---|---|
| `raw_retention_months` | **Keep event data (months)** | **Settings → Server configuration → Data retention** | keep everything | `owa_event_raw`, and the Domstream module's recording tables while it is active |
| `cube_retention_months` | **Keep reporting data (months)** | The same screen for the install's default; **Property → Data retention** for one Property | the same as event data | That Property's reporting cube, `owa_event_<property id>` |

Both take 1 to 1200 months and need `edit_settings`. A Property's reporting window longer than the event-data window is treated as the event-data window: a cube is built from raw, so it cannot reach further back. Both are stored in the database; see [[Settings|v2-Settings]].

### When data is deleted

The daily `rotate-partitions` job (`cmd=partition-rotate`) applies the windows. It drops a partition only when every day in it is older than the window, so data can outlive its window by up to one partition. Dropping a partition takes milliseconds whatever it holds. See [[Partitioning|v2-Partitioning]].

| Change | What happens at the next run |
|---|---|
| Event data shorter | Older event data is deleted. **This cannot be undone.** Saving asks first, under **Delete event data older than** *n* **months?**, with **Save and delete**. Changing it back before the run keeps everything |
| Event data longer | Nothing more is deleted. What was deleted does not come back |
| Reporting data shorter | Reports stop showing the older months. Event data is kept. Saving asks first, under **Shorten reporting data?** |
| Reporting data longer | The newly covered months are rebuilt from event data in the background. Saving asks first, under **Rebuild older reporting data?**, with an estimated rebuild time and **Save and rebuild** |

To see what a window would do before saving it:

```bash
php cli.php cmd=partition-rotate --dry-run                                # what the saved windows do now
php cli.php cmd=partition-rotate --dry-run raw-months=24                  # a 24-month event-data window
php cli.php cmd=partition-rotate --dry-run cube-months=6 property=<id>    # a 6-month window on one Property
```

`partition-rotate` takes no `keep=`: one given it is refused with **keep= is gone: retention is the raw_retention_months setting, and cube_retention_months per Property.** For a one-off prune that is not bound by the settings, use `cmd=partition-drop`; see [[Partitioning|v2-Partitioning#partition-drop]].

## Everything 2.0 keeps, and what removes it

| Data | Where | Removed by | When |
|---|---|---|---|
| Tracked events | `owa_event_raw` | `rotate-partitions` | Outside `raw_retention_months`. Never when it is blank |
| Reporting data | `owa_event_<property id>` | `rotate-partitions` | Outside the Property's `cube_retention_months` |
| Page interaction recordings | The Domstream module's tables | `rotate-partitions` | Outside `raw_retention_months` |
| The visitor store | `owa_visitor_acquisition` | `rotate-partitions` | A visitor not seen for **14 months** with no event left in `owa_event_raw`. Not governed by the windows. See [[Data Model\|v2-Data-Model#when-rows-are-removed]] |
| The file queue's processed batches | `owa-data/queue/archive/` | The daily `prune-tracker-ingest-archive` job | Batches older than `raw_retention_months`. **Never when it is blank** |
| Dead letters (beacons that failed every retry) | `owa-data/queue/dead-letter/`, or the AWS SQS `-dlq` queue | The daily `replay-tracker-ingest` job | Those older than `raw_retention_months`. AWS SQS also deletes a message after the queue's retention period, fourteen days at most |
| One-off jobs | `owa_job_queue` | The daily `prune-job-queue` job | Done ones after 7 days, failed ones after 30 |
| Spam block counts | `owa_spam_block` | Nothing | One row per day, Profile and rule |
| Notifications | `owa_notification` | Nothing | See [[Notifications\|v2-Notifications]] |
| The error log | `owa-data/logs/errors_<hash>.txt` | Nothing | Rotate it with your system's log rotation |

With `raw_retention_months` blank and `archive_old_events` on, which is the default, every processed batch of the file queue stays in `archive/`. That includes beacons queued only because their database write failed. To prune it without a retention window, run `cmd=prune-event-queue-archives interval=<seconds>`, from a job of your own in `OWA_SCHEDULED_JOBS` or by hand, or set `archive_old_events` off in `owa-config.php` so processed batches are deleted:

```php
define( 'OWA_ARCHIVE_OLD_EVENTS', false );
```

The jobs are on [[Scheduled Jobs|v2-Scheduled-Jobs]]; each runs only while the `schedule-run` cron entry does.

## Reference data that goes stale

Two lookups read data files that age. Neither fails when stale: they keep answering, and the reports look normal.

| Data | Refreshed by | Scheduled? | `instance-info` warns |
|---|---|---|---|
| User-agent patterns, `owa-data/conf/ua-parser/regexes.php` | `cmd=ua-update-definitions` | **No** | When the file is over 180 days old, or was never downloaded |
| GeoLite2 database, while the MaxMind GeoIP module is active | `cmd=geoip-update-db` | **Yes**: `refresh-geoip-db`, weekly, once a licence key is set | When the configured edition's file, such as `GeoLite2-City.mmdb`, is missing or over 60 days old |

### User-agent patterns

```bash
php cli.php cmd=ua-update-definitions
```

Downloads the current patterns that identify browsers, devices and crawlers from the uap-core project, and writes them to `owa-data/conf/ua-parser/` (`ua_regexes_dir`), outside the code, so an upgrade keeps them. The patterns bundled with the PHP library are as old as the library's last release, so updating the dependency does not refresh them. `--dry-run` downloads and reports, writing nothing.

It is not scheduled because it makes an outbound request to a third party. To schedule it, add a job in `owa-config.php`:

```php
define( 'OWA_SCHEDULED_JOBS', array(
    'refresh-ua-patterns' => array(
        'command'  => 'ua-update-definitions',
        'schedule' => '@monthly',
    ),
) );
```

### GeoIP database

See [[MaxMind GeoIP|v2-MaxMind-GeoIP]].

## Related

- [[Partitioning|v2-Partitioning]]: how partitions are added, merged and dropped
- [[Reporting Cubes|v2-Reporting-Cubes]]: cube builds and rebuilds
- [[Upgrading from 1.x|Upgrading-from-1.x#retention]]: choosing a window before migrating 1.x history
