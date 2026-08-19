OWA derives a dimension's id from its own content — a document's id from its URL, a user agent's from its string — so that any node can compute an id without asking the database. That property is what lets a tracking node log events with no database round trip at all.

Those ids used to be 32-bit. A 32-bit space collides at ordinary scale: measured over eight trials, the first collision arrived at a median of about **96,000 distinct values**. Two different pages sharing an id are merged in every report that touches them, silently and permanently. At 63 bits, a table of ten million rows carries roughly a 0.0005% chance of a single collision.

New installations are created with 63-bit ids and never need any of this. An existing installation keeps deriving 32-bit ids until you convert it, so its data stays internally consistent in the meantime. There is no hurry, and no partial state to worry about while you wait.

## Prepare first, and the migration gets much smaller

The conversion's cost is driven almost entirely by **how many fact rows it has to touch**, not by how many dimension ids it has to plan. Two preparation steps therefore make far more difference than anything you can do to the conversion itself.

### 1. Partition the fact tables first

Convert to partitioned tables **before** converting ids, not after.

The fact-key rewrite is issued one partition at a time. On a partitioned table each statement is bounded — it touches one month, holds a short lock, and every partition except the current one is data nothing is writing to. On an unpartitioned table the same work becomes one statement per key column across the whole table: a longer lock, and a much larger working set per statement.

The verification pass that follows the rewrite is scoped the same way, and benefits the same way.

```bash
/path/to/php cli.php cmd=partition-init --dry-run
/path/to/php cli.php cmd=partition-init
```

See [[Partitioning Fact Tables|Partitioning-Fact-Tables]].

### 2. Drop history you do not need

This is the single biggest lever available to you. Every fact row you remove beforehand is a row the rewrite never has to update and the verification never has to scan.

Once the tables are partitioned, dropping old data is a metadata operation rather than a mass delete:

```bash
/path/to/php cli.php cmd=partition-drop older-than=24months
```

If two years of history is more than you report on, pruning to what you actually use can remove most of the work before it starts. Take a backup first — this is not reversible.

Doing it in this order matters: `partition-drop` needs partitions to drop, so partitioning has to come first.

## Running the conversion

Take a database backup. Then look at what it intends to do:

```bash
/path/to/php cli.php cmd=rederive-dimension-ids --dry-run
```

The dry run changes nothing and reports what would be converted. When you are ready:

```bash
/path/to/php cli.php cmd=rederive-dimension-ids
```

It runs in three phases:

1. **Plan.** Every dimension row's new id is computed and written to a temporary map table. Nothing else has changed yet.
2. **Rewrite.** Each dimension row is copied to its new id, every fact key is repointed at the copy, and only then is the original removed. Both ids resolve throughout, so a report run mid-migration still resolves every dimension.
3. **Verify.** Nothing is declared finished until the data says so — no narrow keys left, and every sampled row's content re-deriving to the id it is stored at. Only then does the installation switch to deriving 63-bit ids.

**It is resumable.** A run that is killed part way can simply be run again. Old ids are below 2³² and new ones are 63-bit, so applying the map twice is a no-op, and what remains to do is visible in the data rather than in any bookkeeping.

## Timing and performance

The work is dominated by **storage I/O**, not by CPU and not by row count on its own. Every fact row read has to be matched against the id map, and if that map cannot stay in the database's buffer pool, each match becomes a disk read.

Measured on a test installation of roughly 136,000 dimension ids and 2.5 million fact rows across nine partitioned fact tables:

| storage | whole conversion |
|---|---|
| 3,000 IOPS | **about 8 minutes** |
| 100 IOPS (exhausted burst credits) | did not finish inside 90 minutes |

The same single query, unchanged, took **5 seconds** on the first and **226 seconds** on the second. That is the entire difference between a conversion you run over a coffee and one that outlasts any sensible maintenance window.

**Check your I/O headroom before you start.** This matters most on burstable cloud storage, where sustained scanning drains an I/O credit balance and then throttles hard to a low baseline — and once you are at baseline, credits stop accruing, so it does not recover on its own while the work continues. On AWS RDS that is the `BurstBalance` metric on `gp2` volumes; `gp3` and provisioned IOPS have a guaranteed baseline and no credit pool to exhaust. A small `gp2` volume can have a baseline as low as 100 IOPS regardless of how much CPU the instance has.

Two symptoms tell you that is what you are looking at: CPU sits idle while everything crawls, and queries that should be fast are uniformly slow rather than one query being slow.

As a rough planning figure on healthy storage, budget a few minutes per million fact rows, and remember that this scales with the rows you keep — which is why pruning first pays for itself.

## What it leaves behind, on purpose

Two categories of row are reported and deliberately left alone. Neither means the conversion failed.

**Rows with no content to hash.** A host row carrying only an IP address, for instance, has nothing to derive an id from. Nothing will ever derive those ids again either, so leaving them costs nothing:

```
5,199 dimension row(s) hold no content to derive an id from ...
```

**Rows keyed on a column that is no longer hashed.** An installation with a long history can hold dimension rows whose ids came from an older derivation. Those are left where they are, and that is the correct outcome rather than a compromise: they were never planned, so their fact keys were never repointed, so the fact rows still reference them and the joins still resolve. Converting them would break exactly what it looks like it would repair:

```
owa_host: 25 sampled row(s) remain at a 32-bit id derived from their ip_address
column, alongside 21,166 converted row(s). Nothing derives that id any more, and
their fact keys still point at it, so they are left as they are.
```

**Dangling fact keys** — a fact row pointing at a dimension row that no longer exists — resolved to nothing before the conversion and still do afterwards. Counting them requires a second full pass over every fact table, which roughly doubles the run for a number that changes nothing, so it is off by default:

```bash
/path/to/php cli.php cmd=rederive-dimension-ids --report-dangling
```

## Confirming it worked

The command says so when it finishes:

```
Done. This installation now derives 63-bit ids.
```

To check afterwards, load any page in a browser and confirm the resulting dimension ids are 63-bit — anything at or above 4294967296. Reports resolving normally is the other half of the answer: it means each dimension row's content still derives to the id it is stored at, which is the property every lookup depends on.

See [[rederive-dimension-ids|Command-Line-Interface-(CLI)#rederive-dimension-ids]] and [[Updating]].
