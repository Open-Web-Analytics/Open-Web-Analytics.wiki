> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Home]].

A custom dimension is a value your site sets on its events or visitors, such as a subscription plan or an account tier, made reportable for one Property.

The tracker can send any custom key, and OWA stores all of them. A key becomes reportable only after it is **registered**. Registering adds a column for that key to the Property's [[reporting cube|v2-Reporting-Cubes]], and each cube build fills the column from the stored values.

Registrations belong to a **Property**, because each Property has its own cube. Two Properties can use the same key to mean different things.

## Sending a custom value from the tracker

There are two scopes:

| Scope | Tracker method | What it describes | Where ingest stores it |
|---|---|---|---|
| `event` | `setEventProperty(name, value)` | One thing that happened | `params` on the event's row in `owa_event_raw` |
| `user` | `setUserProperty(name, value)` | The visitor | The visitor's record in the visitor store, as the latest value plus the time it was set |

```javascript
owa_cmds.push( ['setEventProperty', 'plan', 'pro'] );
owa_cmds.push( ['setUserProperty', 'account_tier', 3] );
```

Both methods hold the value in memory for the rest of the page and attach it to every event the tracker sends from that page. Nothing goes into a cookie. On the next page, the value is gone until your code sets it again. A user property still persists after that, because the server keeps it on the visitor's record.

- **Names** must start with a letter and contain only letters, digits and underscores, up to 40 characters. The tracker ignores any other name and writes a debug message.
- **Numbers.** A JavaScript number is sent as a number. Everything else is sent as a string. `NaN` and `Infinity` are sent as strings.
- **There is no session scope.** A value that describes a session is derived from that session's own events at build time. The tracker does not carry one.
- **Limit per event.** Ingest keeps up to 25 custom properties of each scope on one event. Ingest drops any beyond that, logs a notice, and still records the event.

`setCustomVar(slot, name, value, scope)` from 1.x still works. A `visitor` scope maps to `setUserProperty`, and every other scope maps to `setEventProperty`. The slot number is ignored, so two calls with the same name now set the same property.

## Registering a dimension

### From the admin screens

Open the **Custom Dimensions** screen, listed among the Property's settings in the site navigation. Then choose **Register New Custom Dimension**. You need the `edit_settings` capability.

| Field | Meaning |
|---|---|
| **Name** | The key exactly as the tracker sets it. For `setEventProperty('plan', …)`, the name is `plan`. |
| **Label** | What reports call it. Defaults to the name. |
| **Scope** | `event` or `user`. It must match the method the site uses. |
| **Type** | `string`, `integer` or `decimal`. It cannot be changed later. To change it, de-register the dimension and register it again. |

The screen refuses a registration that would break a rule below, shows the reason next to the field, and keeps what you typed.

### From the command line

```bash
php cli.php cmd=custom-dimension-register property=<id> key=plan scope=user
php cli.php cmd=custom-dimension-register property=<id> key=tier scope=event type=integer
php cli.php cmd=custom-dimension-register property=<id> key=plan,tier,region scope=event
php cli.php cmd=custom-dimension-list property=<id>
```

The [[Command Line Interface|v2-Command-Line-Interface]] page has the full argument reference for the `custom-dimension-*` commands. These commands need the `edit_modules` capability.

To register several keys, list them in one `key=a,b,c` argument. Adding columns rebuilds the whole table, and one command adds all of its columns in a single rebuild.

### Rules

- A key must match the tracker's naming rule above.
- The column name is `cd_` followed by the key in lowercase: `plan` becomes `cd_plan`. Column names ignore case, so `Plan` and `plan` count as the same dimension, and the second registration is refused.
- A string dimension is stored at up to 64 characters. The build truncates longer values.
- A value that will not convert to the declared type is stored as empty.
- A Property must have collected data before a dimension can be registered. Its cube is created by the first build after data arrives (see [[Reporting Cubes|v2-Reporting-Cubes]]), and until then there is no table to add a column to.

## How many dimensions a Property can have

**Up to 20 per Property.** A database server can allow fewer, because each dimension adds a column to a cube row that is already wide, and the server's limit on row size decides how many fit.

| Server | Limit that applies | Room for custom dimensions on the current cube |
|---|---|---|
| MySQL 8.4 | 65,535 bytes, MySQL's limit on a row's declared size | the full 20 |
| MySQL 8.0 | about 8,126 bytes, InnoDB's limit on the part of a row stored on the page | 19 |

OWA does not calculate this from column widths. It measures it on your server: it adds test columns to a temporary unpartitioned copy of the cube until the server refuses. The live cube is never touched by the measurement. The Custom Dimensions screen and `cmd=custom-dimension-list` both show the measured figure, as "*n* of *capacity* used". When the measurement cannot run, OWA allows 20, and the server decides when the column is added.

## Registered is not yet reportable

Registering records the request immediately. The column is added later, because adding it rebuilds the cube table. Measured times are 4 seconds on an empty cube and 11 seconds at 1.5 million rows, and longer on a large cube. That is too slow to run inside a web request. A request that times out also does not stop the database from finishing the change.

Each registration has one of three states:

| State | Screen shows | Meaning |
|---|---|---|
| `pending` | Being added | Recorded. The column has not been added yet. |
| `applied` | Reportable | The column exists, and builds fill it. |
| `failed` | Could not be added, with the server's reason | The database refused the column. This usually means the row is full, for example after two registrations that each fit alone but not together. De-register a dimension to make room. |

The column is added by whichever of these runs first. Each runs under the cube's build lock, so it cannot conflict with a build:

- **The next cube build.** Every build adds pending columns before it starts, and the scheduled `rebuild-cube` job runs every 5 minutes. A refused column does not stop the build. The rest of the cube is built, and that dimension stays unfilled.
- **The `apply-custom-dimensions` job**, which runs every 15 minutes. When nothing is pending, it does one indexed read. See [[Scheduled Jobs|v2-Scheduled-Jobs]].
- **The command line.** `cmd=custom-dimension-register` adds the column immediately, because a CLI process has no request timeout. Add `--defer` to leave the work to the build or the job instead. `cmd=custom-dimension-apply` applies whatever is pending.

All changes waiting for one cube are applied in a single table rebuild, however many have built up.

## History is not filled automatically

A new column is empty for every row already in the cube. Builds fill it from then on.

To fill it for earlier dates, rebuild that range:

```bash
php cli.php cmd=cube-rebuild property=<id> from=20260101
```

This works because the raw values are kept: event properties are in `owa_event_raw.params`, and user properties are on the visitor store's records. You can backfill as far back as your raw data goes. The rebuild's cost depends on how much of the cube it rewrites. See [[Reporting Cubes|v2-Reporting-Cubes]].

## User-scoped values apply to a visitor's earlier events too

A build writes each visitor's **current** value of a user property onto **every** cube row for that visitor, including events from before the value was set. A rebuild over old dates writes the value as it is at rebuild time.

A user-scoped dimension therefore gets a second column, `cd_<key>_set_ts`, which records when the value was set. To count only events that happened after the value took effect, filter on `cd_<key>_set_ts <= ts`.

## De-registering

Choose **Remove** on the Custom Dimensions screen, or run:

```bash
php cli.php cmd=custom-dimension-deregister property=<id> key=plan
```

The registration is deleted immediately. From then on, builds stop filling the column. The column itself, and the values in it, are dropped at the next reconcile:

- The command line drops it immediately unless you pass `--defer`.
- After a removal on the screen, the next cube build drops it.

Dropping the column loses only values that can be rebuilt. The originals stay in raw, so registering the key again and rebuilding the range restores them.
