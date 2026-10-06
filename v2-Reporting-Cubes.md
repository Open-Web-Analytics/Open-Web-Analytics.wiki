> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Home]].

Every report in OWA 2.0 reads from a **reporting cube**: one table per Property, named `owa_event_<property id>`. Each row is an event from `owa_event_raw` together with the values a build derives for it, such as session source, channel, entrance and exit flags, and new vs returning. [[Data Model|v2-Data-Model]] covers the tables themselves.

**A cube is built by the scheduler and nothing else.** Tracking writes only to raw. If the scheduler is not running, reports do not update and a new Property never gets a cube.

## When cubes are built

The `rebuild-cube` job runs `cmd=cube-rebuild` **every five minutes**. The minute it starts on is offset per install, so several installs sharing one database server do not all start at the same moment. A run covers **yesterday and today**. Including yesterday lets a session that was still open at midnight get its exit page once it closes.

Most runs are cheap. A partition is skipped when:

- nothing has reached raw for that Property since the partition was last built, **and** the build came at least one session length (`session_length`, 30 minutes by default) after the newest arrival, so every session in it had closed; or
- it is empty both in raw and in the cube.

A quiet Property therefore costs one scan per partition and no rewrite. An active Property rebuilds today's partition on each run.

Two runs never build the same cube at once. Each run takes a lock per cube, and a run that finds a cube locked skips it. The run that holds the lock produces the same result.

To change the cadence, retune the job in `owa-config.php` (see [[Scheduled Jobs|v2-Scheduled-Jobs]]):

```php
define( 'OWA_SCHEDULED_JOBS', array(
    'rebuild-cube' => array( 'schedule' => '0,15,30,45 * * * *' ),
) );
```

### A new Property's first build

**A cube is created on the Property's first data.** It is not created when the Property is saved, and not by tracking. On the first run after a Property has collected anything, `rebuild-cube` creates its cube and builds it **back to the first day raw holds for that Property**, so traffic collected before cron was set up is included. A Property that has never collected anything has no cube.

That first build reaches no further back than the Property's cube retention window (the Data Retention settings), because the next partition rotation would drop anything older.

After an upgrade from 1.x, the first build covers all migrated history and takes far longer than later runs. As a rough guide, allow 1.5 to 3 minutes per 100,000 events. See [[Upgrading from 1.x|Upgrading-from-1.x]].

### Catching up after a gap

A scheduled run checks how far back the cube is complete before it builds yesterday and today. A partition counts as **settled** when it was last built after its period ended and the sessions open at that moment had timed out. The run walks back from yesterday, collecting every partition that is unsettled or empty while raw has rows for it, and stops at the first settled one. It then builds from the oldest it found.

Partitions are built **oldest first, and a run stops at the first failure**. Everything a run leaves built is therefore contiguous, and the next run resumes where the last one stopped. After an outage, a downed cron, or a failing build, the next working run fills the gap without anyone naming dates.

Catch-up applies only to a run given no dates. A range you name is built exactly as named.

## Running a build by hand

```bash
php cli.php cmd=cube-rebuild                                # yesterday and today, with catch-up
php cli.php cmd=cube-rebuild from=20260901                  # that date through to today
php cli.php cmd=cube-rebuild from=20260901 to=20260930      # a closed range
php cli.php cmd=cube-rebuild days=3                         # the last 3 days, today included
php cli.php cmd=cube-rebuild property=<id>                  # only that Property's cube
php cli.php cmd=cube-rebuild days=3 --dry-run               # print the statements, run nothing
php cli.php cmd=cube-rebuild steps=1                        # per-step timings and counts
```

| Argument | Meaning |
|---|---|
| `from=yyyymmdd` | Start of the range. With no `to`, the range runs through today. |
| `to=yyyymmdd` | End of the range, inclusive. With no `from`, the range starts today. |
| `days=N` | The last N days, today included. N must be 1 or more. |
| `property=<id>` | Build only this Property's cube, whether or not it has collected anything in the range. |
| `--dry-run` | Print each partition's build statement and change nothing. Says whether a missing cube would be created. |
| `steps=1` | After each partition, print the time and row count of every build step. |

With no `property=`, a run covers every existing cube, every Property with raw rows in the range, and every Property that has collected but has no cube yet.

It requires the `edit_modules` capability.

**The dates select partitions, not days.** A build replaces whole partitions, so `from=20260915 to=20260915` rebuilds whatever partition holds 15 September. That is one day in the cube's daily front, and a whole month further back. The command prints what each range resolved to:

```
owa_event_3: 20260915 to 20260915 covers 1 partition(s).
```

A named range that reaches further back than the cube's oldest partition adds the partitions needed first, back to the start of the range or to the first day in raw, whichever is later.

Rebuilding is **convergent**. Building a partition twice gives the same result, so a rebuild is always safe to run again. It is the way to apply a change to channel rules or other build-time configuration to past data.

### What a build of one partition does

1. Copies the partition's raw rows for the Property into a staging table, deriving the cube's columns.
2. Checks that the staging table holds exactly as many rows as raw. If the counts differ, it stops and the live cube is unchanged.
3. Swaps the staging table in for the partition (`EXCHANGE PARTITION`). Reports keep reading the old rows until that moment.

A partition holding days that raw no longer has, because raw's partitions were dropped by hand with `partition-drop only=raw`, is left as built rather than rebuilt from nothing. The command says so for each one.

## Before a cube exists

A report for a Property with no cube shows a notice in place of the report:

| Notice | Cause | What to do |
|---|---|---|
| **This Profile belongs to no Property.** | Cubes are per Property. | Assign the Profile to a Property. |
| **Reports need the job scheduler.** | The scheduler is not running. | Add the cron line the notice shows. |
| **No reporting data yet.** | The scheduler is running and the first build with data has not happened. The notice says when the next build is due. | Wait, or run `cmd=cube-rebuild`. The Tracking Tag page shows whether any data has arrived. |

The REST API answers the same condition with **HTTP 409** and a `notReady` object carrying the state and message. A report that is ready but has no rows answers 201 with an empty result.

## "Data as of"

Report screens show **Data as of** with a time: the newest build time among the cube rows the report read. Settled partitions are not rebuilt, so their older build times are not counted.

The time alone can look recent while a day is missing, so the line carries a warning when:

- the scheduled build is not running; or
- the last scheduled build stopped on this Property's cube.

Users who can see the Reporting Cubes screen get a **details** link to that cube's page. The REST API returns the same time as `asOf`.

## The Reporting Cubes screen

**Administration → General → Reporting Cubes** lists every cube, and every Property that has collected but has no cube yet, worst first. It requires the `edit_modules` capability. It is read-only. Where something needs doing, it names the command.

Each cube gets a set of checks. Its colour is the worst of them:

| Level | Meaning |
|---|---|
| **Red** | Reports are wrong, or will stop updating unless someone acts. |
| **Yellow** | Something is off that the next scheduled build, or time, will resolve. |
| **Green** | Nothing to do. |

| Check | Red | Yellow |
|---|---|---|
| Scheduled build | The scheduler is not running, or the `rebuild-cube` job is not being run. | — |
| Cube | Not created yet, and the scheduler is down. | Not created yet; raw has data, and the next build creates it. |
| Last build | The last run stopped on this cube. Shows the partition and the reason. | The scheduled build has never run. |
| Built through | Days before yesterday are unsettled, and the build is not reaching them. | Days before yesterday are unsettled; the next run rebuilds from there. |
| Partitions | Rows are in the catch-all partition, or the dated partitions end within 7 days. | Dated partitions end within 30 days, or today is not in a daily partition. |
| Custom dimensions | — | A dimension is waiting for its column, or its column could not be added. |

The cube's own page shows the last 14 days side by side: raw rows, cube rows, the partition holding each day, when it was built, and whether it is settled. A day where raw has rows and the cube has none, or where the two disagree on a settled day, is a gap.

## Partitions

A cube is partitioned by day of event (`yyyymmdd`), in two tiers:

- **About two months of daily partitions around today.** A build replaces one day's partition, not a month's.
- **Ten further months of lead** at the granularity the rest of the table uses (monthly unless you have reorganized it).

The daily `rotate-partitions` job (`cmd=partition-rotate`) keeps this shape. It merges the daily partitions of a finished period back into one, carves the next period into days, extends the lead, and drops partitions older than the retention window. A cube settles at around 60 daily and 72 total partitions.

Two partition states turn the Partitions check red:

- **Rows in the catch-all.** The dated partitions ran out and rows landed in the final `MAXVALUE` partition, which no build can rebuild. Run `cmd=partition-rotate` and check that its job runs.
- **Today is not in a daily partition.** Every build then rewrites a whole month. `cmd=partition-rotate` carves the daily front back.

`partition-reorganize` leaves a cube's daily front alone and refuses `granularity=daily` for a cube. See the 1.x [[Partitioning Fact Tables]] page for the partition commands in general.

## Adding columns to a cube

Two things add a column to every cube, or to one cube:

- a release whose schema update adds a column to raw, which every cube also needs;
- registering a [[custom dimension|v2-Custom-Dimensions]], which adds a column to that Property's cube.

**Adding a cube column rewrites the whole table.** MySQL 8 normally adds a column instantly, but a table with an instantly added column can no longer take part in a partition swap, and every later build would fail. OWA adds cube columns with `ALGORITHM=INPLACE`, which writes the column into every row. Reads and writes continue while it runs, but on a large cube it takes minutes and real I/O.

Custom-dimension columns are never added inside the request that registers them. The `apply-custom-dimensions` job adds pending columns every 15 minutes, and each build adds them before it starts. Several pending columns go in one rewrite.

If a column was added to a cube by hand, the build fails at the swap with an error naming MySQL error 1731. The fix is the one the error gives:

```sql
ALTER TABLE owa_event_<property id> FORCE;
```

## Troubleshooting

**Reports say "No reporting data yet" or "Reports need the job scheduler".**

1. Check the scheduler:
   ```bash
   php cli.php cmd=schedule-status
   ```
   If the dispatcher has never run, the output says so and prints the crontab line to add.
2. Check that data is arriving: the Tracking Tag page shows the last event received.
3. Build straight away rather than wait for the next run:
   ```bash
   php cli.php cmd=cube-rebuild
   ```

**"Data as of" is old, or carries a warning.** Open the Reporting Cubes screen. The Last build check shows where the run stopped and why. `cmd=schedule-status` shows the same message for the `rebuild-cube` job. Once the cause is fixed, the next scheduled run resumes from that partition.

**A build fails with "built N rows from M raw rows. Not swapped."** The live cube is unchanged. Rerun with `steps=1` to see which step misbehaved, and report it with the output.

**A build says "No dated partition … covers …".** The cube's dated partitions do not reach the range. Run `cmd=partition-rotate` to extend the lead.

**The run reports raw rows that "belong to a site id no Property claims".** Those rows are in no cube. Either a Profile was deleted while its rows remain, or beacons quoted a site id that was never issued.

**"Another build of … is already running".** Another run holds that cube's lock. The lock lapses 30 minutes after the last partition finished, so a crashed run does not block builds for long.
