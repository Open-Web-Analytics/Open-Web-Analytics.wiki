> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Keeping An Install Healthy|Keeping-An-Install-Healthy]].

How long OWA keeps what it tracks, and the reference data that goes stale unless it is refreshed. **By default nothing tracked is ever deleted.**

## The retention windows

**Settings → Server configuration → Data retention** sets both windows for the whole installation.

![The Data retention screen, with both windows blank](images/v2/data-retention/install.png)

| Control | What it does |
|---|---|
| **Keep event data (months)** | How many months of tracked events to keep, including page interaction recordings. Blank keeps everything. Older months are deleted at the next daily maintenance run and **cannot be recovered** |
| **Keep reporting data (months)** | How many months reports can show, for every Property that does not set its own. Blank is the same as event data. Older months leave the reports; the event data is kept |
| **Save** | Saves the screen, asking first when the change deletes data or changes what reports show (below) |

Both take 1 to 1200 months. A reporting window longer than the event-data window is treated as the event-data window.

When a save changes what is kept, a confirmation says what will happen at the next run:

| Change | The confirmation | What happens at the next run |
|---|---|---|
| Event data shorter | **Delete event data older than** *n* **months?**, with **Save and delete** | The older event data is deleted, with an estimate of how many events. Changing the window back before the run keeps everything |
| Event data longer | None, unless reporting data gets longer with it | Nothing more is deleted. What was deleted does not come back |
| Reporting data shorter | **Shorten reporting data?** | Reports stop showing the older months |
| Reporting data longer | **Rebuild older reporting data?**, with **Save and rebuild** | The newly covered months are rebuilt from event data in the background. The confirmation estimates how long that takes |

![The confirmation before a shorter event-data window is saved](images/v2/data-retention/delete-confirm.png)

## A Property's reporting data

**Settings → Property → Data retention** sets **Keep reporting data (months)** for the chosen Property alone. Its **Override** switch works as on every Property screen; see [[Settings|v2-Settings#how-a-value-is-inherited]]. Saving asks first, as above.

![A Property's Data retention screen](images/v2/data-retention/property.png)

## When data is deleted

The daily `rotate-partitions` job applies the windows. It drops a partition only when every day in it is older than the window, so data can outlive its window by up to one partition. See [[Partitioning|v2-Partitioning]].

To see what a window would do before you save it:

```bash
php cli.php cmd=partition-rotate --dry-run                                # what the saved windows do now
php cli.php cmd=partition-rotate --dry-run raw-months=24                  # a 24-month event-data window
php cli.php cmd=partition-rotate --dry-run cube-months=6 property=<id>    # a 6-month window on one Property
```

For a one-off prune outside the windows, use `cmd=partition-drop`; see [[Partitioning|v2-Partitioning#partition-drop]].

## Everything 2.0 keeps, and what removes it

| Data | Removed by | When |
|---|---|---|
| Tracked events and page interaction recordings | `rotate-partitions` | Outside **Keep event data**. Never when it is blank |
| Reporting data | `rotate-partitions` | Outside the Property's **Keep reporting data** |
| The visitor store | `rotate-partitions` | A visitor not seen for **14 months** who has no event left. Not governed by the windows. See [[Data Model\|v2-Data-Model#when-rows-are-removed]] |
| The file queue's processed batches, `owa-data/queue/archive/` | The daily `prune-tracker-ingest-archive` job | Older than **Keep event data**. **Never when it is blank** |
| Dead letters (beacons that failed every retry), `owa-data/queue/dead-letter/` or the AWS SQS `-dlq` queue | The daily `replay-tracker-ingest` job | Older than **Keep event data**. AWS SQS also deletes a message after the queue's retention period, fourteen days at most |
| One-off jobs | The daily `prune-job-queue` job | Done ones after 7 days, failed ones after 30 |
| Spam block counts | Nothing | One row per day, Profile and rule |
| Notifications | Nothing | See [[Notifications\|v2-Notifications]] |
| The error log, `owa-data/logs/errors_<hash>.txt` | Nothing | Rotate it with your system's log rotation |

With **Keep event data** blank, every processed batch of the file queue stays in `archive/`. To prune it without a window, run `cmd=prune-event-queue-archives interval=<seconds>` by hand or as a job of your own, or turn archiving off in `owa-config.php` so processed batches are deleted:

```php
define( 'OWA_ARCHIVE_OLD_EVENTS', false );
```

The jobs are on [[Scheduled Jobs|v2-Scheduled-Jobs]]; each runs only while the `schedule-run` cron entry does.

## Checking an install

`php cli.php cmd=instance-info` reports the retention windows, the age of the user-agent patterns and the GeoIP database, and the rest of the installation's state; see [[Command Line Interface|v2-Command-Line-Interface#instance-info]]. The **Data** section of **System health** shows the size of the event table, the oldest partition holding data, the retention window, and whether `rotate-partitions` is running.

## Reference data that goes stale

A stale file causes no error, and the reports look normal.

| Data | Refreshed by | Scheduled | `instance-info` warns |
|---|---|---|---|
| User-agent patterns, which identify browsers, devices and crawlers | `cmd=ua-update-definitions`. `--dry-run` downloads and reports, writing nothing | **No**; see [[Scheduled Jobs\|v2-Scheduled-Jobs#what-the-default-jobs-do-not-do]] to add a job | When the file is over 180 days old, or was never downloaded |
| The GeoLite2 database, while the MaxMind GeoIP module is active | `cmd=geoip-update-db` | **Yes**: `refresh-geoip-db`, weekly, once a licence key is set. See [[MaxMind GeoIP\|v2-MaxMind-GeoIP#updating-the-database]] | When the edition's file is missing or over 60 days old |

The patterns that ship with OWA are only as recent as the parser library's last release. An upgrade keeps downloaded ones.

## Roles and Permissions

Both screens are for administrators. See [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

Choose a retention window before migrating 1.x history: see [[Upgrading from 1.x|Upgrading-from-1.x#retention]].
