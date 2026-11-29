> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Partitioning Fact Tables|Partitioning-Fact-Tables]].

OWA's event tables are partitioned by day of event (`yyyymmdd`), with MySQL `RANGE` partitioning. Old data is deleted by dropping whole partitions, and a cube build replaces one day at a time. Every partitioned table is created partitioned.

## What is partitioned

| Table | Created | Layout |
|---|---|---|
| `owa_event_raw` | By the installer, or by the first 2.0 update on an upgrade | Monthly by default |
| `owa_event_<property id>`, each Property's reporting cube | By the first cube build of the Property | About two months of daily partitions around today, monthly beyond. See [[Reporting Cubes\|v2-Reporting-Cubes#partitions]] |
| `owa_domstream_chunk` and `owa_domstream_payload` | When the Domstream module is activated | Monthly by default |

The commands find these tables themselves: every active module's partitioned tables, and every cube in the database, including the cube of a deleted Property.

Each partition is named `p` and the first day it holds, such as `p20260101`, and holds the days before the next partition's first day.

## How a table is laid out

From oldest to newest:

| Part | What it is | Kept by |
|---|---|---|
| **The old tier** | Periods older than `partition_detail_months` (36 by default), merged into blocks of whole calendar years. A block grows past one year, up to five, only when the table would otherwise exceed the partition ceiling | `rotate-partitions` merges, and splits back when the ceiling allows |
| **The detail window** | The last `partition_detail_months` months, at the table's own granularity | — |
| **The lead** | Empty partitions for the next twelve months | `rotate-partitions` extends it |
| **The catch-all** | `pmax`, `VALUES LESS THAN (MAXVALUE)`, after the lead. Empty in normal operation | — |

A granularity is `monthly`, `half-month` (cut on the 1st and 16th) or `quarter-month` (the 1st, 8th, 15th and 22nd). A change of granularity rewrites one month at a time.

A table created by an install covers the current month and the next twelve. The first cube build of a Property adds partitions to its cube back to the earliest day it builds.

### The catch-all

The catch-all holds any row dated after the last bounded partition. A retention window does not drop rows in it, and a cube build does not replace them. The next `partition-rotate` moves them into dated partitions as it extends the lead. The more rows there are, the longer that takes.

With the scheduler running, the catch-all stays empty. If `rotate-partitions` stops, the lead lasts a year before rows reach it. `cmd=partition-status` reports the rows in the catch-all and how many days of lead are left, and the **Reporting cubes** screen shows a cube with rows in it as **Action needed**.

## The rotate job

`rotate-partitions` runs `cmd=partition-rotate` daily, at a time each install derives for itself, on the servers whose role runs the scheduler. Each run, for each table:

1. On a cube, merges a month's daily partitions back into the table's granularity once the month's last day is more than `cube_rebuild_window_days` (7) days old.
2. Extends the lead to twelve months ahead.
3. Merges periods older than the detail window into year blocks. No merge crosses the table's retention cutoff.
4. Drops the partitions wholly older than the retention window: `raw_retention_months` for raw and Domstream's tables, the Property's `cube_retention_months` for a cube. Nothing is dropped while the window is blank.
5. On a cube, carves the next period into days.

Then it deletes expired rows from the visitor store, and queues a rebuild for any cube whose window now reaches further back than it holds. See [[Data Retention|v2-Data-Retention]] for the windows.

A partition change waits at most 5 seconds for its table. When the table is in use, that change is skipped and the next run tries again.

## Commands

All four require `edit_modules` and run on the `full` server. Run `partition-status` first; every other command takes `--dry-run`.

> The tables below are generated from the code. To change them, change the code; an edit to a generated section is overwritten.

### partition-status

<!-- BEGIN GENERATED: cli-partition-status -->

| Argument | Value | Default | Description |
|---|---|---|---|
| `table=<name>` | Text. |  | Report only this table. |

<!-- END GENERATED: cli-partition-status -->

```bash
php cli.php cmd=partition-status
php cli.php cmd=partition-status table=owa_event_raw
```

For each table: its partition count against the ceiling, what it covers at what granularity, the catch-all's rows, and how long the lead lasts. It reads only metadata, apart from counting the catch-all's rows.

### partition-rotate

<!-- BEGIN GENERATED: cli-partition-rotate -->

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

<!-- END GENERATED: cli-partition-rotate -->

`keep=` is refused. The [[Data Retention|v2-Data-Retention]] settings set how much is kept. With `--dry-run`, `raw-months=`, `cube-months=` and `property=` try a window without saving it:

```bash
php cli.php cmd=partition-rotate --dry-run
php cli.php cmd=partition-rotate --dry-run raw-months=24
php cli.php cmd=partition-rotate --dry-run cube-months=6 property=<id>
```

### partition-drop

<!-- BEGIN GENERATED: cli-partition-drop -->

| Argument | Value | Default | Description |
|---|---|---|---|
| `older-than=<cutoff>` | A date, yyyymmdd, or a period back from today, such as `90days`, `18m` or `2years`. | Required | A date (yyyymmdd) or a period back from today, such as 12months, 18m or 2years. |
| `only=<raw\|cubes>` | One of `raw`, `cubes`. |  | Drop from the raw event tables only, or from every reporting cube only. |
| `property=<id>` | An existing Property's id. |  | Drop only from this Property's cube. |
| `table=<name>` | Text. |  | Drop only from this table. |
| `--force` | A switch. |  | Proceed when every historical partition of a table would be dropped. |
| `--dry-run` | A switch. |  | Report what would be dropped, and change nothing. |

<!-- END GENERATED: cli-partition-drop -->

A one-off prune. It drops only partitions wholly older than the cutoff, and says from which date data is kept. The catch-all is never dropped.

```bash
php cli.php cmd=partition-drop older-than=2years --dry-run
php cli.php cmd=partition-drop older-than=2years only=raw
php cli.php cmd=partition-drop older-than=12months property=<id>
```

Dropped data is gone. A cube's months can be rebuilt from raw while raw still holds them; months dropped from raw cannot. A cube whose months were pruned from raw keeps them as they were built.

### partition-reorganize

<!-- BEGIN GENERATED: cli-partition-reorganize -->

| Argument | Value | Default | Description |
|---|---|---|---|
| `granularity=<monthly\|half-month\|quarter-month\|daily>` | One of `monthly`, `half-month`, `quarter-month`, `daily`. | Required | The new partition size. daily is refused for a cube. |
| `from=<yyyymmdd>` | A date, yyyymmdd. |  | Reorganize from this date. |
| `to=<yyyymmdd>` | A date, yyyymmdd. Not before `from=`. |  | Reorganize up to this date. |
| `table=<name>` | Text. |  | Reorganize only this table. |
| `--force` | A switch. |  | Proceed when the result needs more partitions than the ceiling allows. |
| `--dry-run` | A switch. |  | Report the plan, and change nothing. |

<!-- END GENERATED: cli-partition-reorganize -->

```bash
php cli.php cmd=partition-reorganize granularity=half-month --dry-run
php cli.php cmd=partition-reorganize granularity=half-month table=owa_event_raw from=20260101
```

Finer partitions make a drop more precise, and add files. On a cube, it changes only the part beyond the daily partitions.

## The partition ceiling

Each partition is a file. OWA holds a table to **400 partitions** by default. A command that would take a table past it is refused, and says what to change; `--force` goes past it.

`partition-reorganize` first merges old periods into year blocks to make room, and is refused only when the table is still over the ceiling. With `--dry-run` it prints both steps and changes nothing.

| Setting | Constant | Default | Effect |
|---|---|---|---|
| `partition_detail_months` | `OWA_PARTITION_DETAIL_MONTHS` | `36` | Months kept at the table's own granularity before merging into year blocks |
| `partition_max_partitions` | `OWA_PARTITION_MAX_PARTITIONS` | `0`, which is 400 | The ceiling |
| `cube_rebuild_window_days` | `OWA_CUBE_REBUILD_WINDOW_DAYS` | `7` | How many recent days of a cube stay in daily partitions that `partition-rotate` will not merge |

All three are config only, set by their constants in `owa-config.php`:

```php
define( 'OWA_CUBE_REBUILD_WINDOW_DAYS', 14 );
```

Raise the ceiling only after checking the database server's `innodb_open_files`. To fit under it, lower `OWA_PARTITION_DETAIL_MONTHS` or use a coarser granularity.

## Related

- [[Data Retention|v2-Data-Retention]]: the windows `rotate-partitions` applies
- [[Reporting Cubes|v2-Reporting-Cubes#partitions]]: a cube's daily partitions
- [[Command Line Interface|v2-Command-Line-Interface]]: every command

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| The seven fact tables, partitioned by `cmd=partition-init` | `owa_event_raw`, the cubes and Domstream's tables, created partitioned. `partition-init` is gone |
| `rotate-partitions` monthly | Daily |
| `keep=` on `rotate-partitions` | The **Data retention** settings. See [[Data Retention\|v2-Data-Retention]] |

The upgrade from 1.x adds partitions back to the earliest migrated day before it writes the history. The partition commands never touch 1.x's fact tables; see [[Upgrading from 1.x|Upgrading-from-1.x#dropping-the-1x-tables]].
