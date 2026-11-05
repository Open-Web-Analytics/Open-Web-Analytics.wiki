> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Home]].

A custom dimension is a value your site sets on its events or visitors, such as a subscription plan or an account tier, given a column of its own in one Property's reporting cube.

The tracker can send any custom key, and OWA stores all of them. A key gets a column only after it is **registered**. Registering adds a column for that key to the Property's [[reporting cube|v2-Reporting-Cubes]], and each cube build fills the column from the stored values.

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

Both methods hold the value in memory for the rest of the page and attach it to every event the tracker sends from that page. Nothing goes into a cookie. On the next page, the value is gone until your code sets it again. The server keeps a user property on the visitor's record, so its last value stays on that record after the page.

- **Names** must start with a letter and contain only letters, digits and underscores, up to 40 characters. The tracker ignores any other name and writes a debug message.
- **Numbers.** A finite JavaScript number is sent as a number. Everything else is sent as a string, including `NaN` and `Infinity`.
- **There is no session scope.** A value that describes a session is derived from that session's own events at build time. The tracker does not carry one.
- **Limit per event.** Ingest keeps a fixed number of custom properties of each scope on one event (see [Rules](#rules)). Ingest drops any beyond that, logs a notice, and still records the event.

`setCustomVar(slot, name, value, scope)` from 1.x still works. A `visitor` scope maps to `setUserProperty`, and every other scope maps to `setEventProperty`. The slot number is ignored, so two calls with the same name set the same property.

The prefixes these values travel under on the wire are on [[Event Properties|v2-Event-Properties]].

## Registering a dimension

### From the admin screens

1. Open **Settings → Property → Custom dimensions**. You need the `edit_settings` capability.
2. Choose **Register New Custom Dimension**. The link appears while the Property has room for another.
3. Fill in the **New Custom Dimension** form and choose **Register Custom Dimension**.

![The Custom Dimensions screen of a Property](images/v2/custom-dimensions-list.png)

| Field | Meaning |
|---|---|
| **Name** | The key exactly as the tracker sets it. For `setEventProperty('plan', …)`, the name is `plan`. |
| **Label** | A display name for the dimension. Defaults to the name. |
| **Scope** | `event` or `user`. It must match the method the site uses. |
| **Type** | `string`, `integer` or `decimal`. It cannot be changed later. To change it, remove the dimension and register it again. |

![The New Custom Dimension form](images/v2/custom-dimensions-register.png)

The form refuses a registration that would break a rule below, shows the reason next to **Name**, and keeps what you typed.

A registered dimension has nothing to edit. Its name is the key the tracker sets and its type is fixed when the column is made.

For a Property that has not collected anything yet, both screens say **This Property has not collected anything yet.** and offer no form.

### From the command line

```bash
php cli.php cmd=custom-dimension-register property=<id> key=plan scope=user
php cli.php cmd=custom-dimension-register property=<id> key=tier scope=event type=integer
php cli.php cmd=custom-dimension-register property=<id> key=plan,tier,region scope=event
php cli.php cmd=custom-dimension-register property=<id> key=plan scope=user --dry-run
php cli.php cmd=custom-dimension-list property=<id>
```

The [[Command Line Interface|v2-Command-Line-Interface]] page has the full argument reference for the `custom-dimension-*` commands. These commands need the `edit_modules` capability.

To register several keys, list them in one `key=a,b,c` argument. Adding columns rebuilds the whole table, and one command adds all of its columns in a single rebuild. `label=` applies only when you register a single key.

### Rules

<!-- BEGIN GENERATED: custom-dimension-limits -->

| Limit | Value |
|---|---|
| A key | matches `^[A-Za-z][A-Za-z0-9_]{0,39}$`: a letter, then letters, digits and underscores, up to 40 characters |
| Its column | `cd_<key>`, lowercased |
| The companion column of a `user` dimension | `cd_<key>_set_ts`, when the value was set |
| Dimensions per Property | 20, or fewer if the database server's row size limit allows fewer |
| A `string` value | up to 64 characters; a build truncates a longer one |
| Custom properties kept on one event, per scope | 25; ingest drops any beyond that and still records the event |

<!-- END GENERATED: custom-dimension-limits -->

- A key follows the same rule as the tracker's names above.
- Column names ignore case, so `Plan` and `plan` count as the same dimension, and the second registration is refused.
- A value that will not convert to the declared type is stored as `NULL`.
- A Property must have collected data before a dimension can be registered. Its cube is created by the first build after data arrives (see [[Reporting Cubes|v2-Reporting-Cubes]]), and until then there is no table to add a column to.

## How many dimensions a Property can have

**Each Property has a cap**, listed under [Rules](#rules). A database server can allow fewer, because each dimension adds a column to a cube row that is already wide, and the server's limit on row size decides how many fit.

| Server | Limit that applies | Room for custom dimensions on the current cube |
|---|---|---|
| MySQL 8.4 | 65,535 bytes, MySQL's limit on a row's declared size | the full cap |
| MySQL 8.0 | about 8,126 bytes, InnoDB's limit on the part of a row stored on the page | 19 |

OWA does not calculate this from column widths. It measures it on your server: it adds test columns to a temporary unpartitioned copy of the cube until the server refuses. The live cube is never touched by the measurement. The Custom Dimensions screen shows the measured figure as "*n* of *capacity* used.", and `cmd=custom-dimension-list` as "*n* of *capacity* used, *m* left.". When the measurement cannot run, OWA allows the cap, and the server decides when the column is added.

## Registered is not yet in the cube

Registering records the request immediately. The column is added later, because adding it rebuilds the cube table. Measured times are 4 seconds on an empty cube and 11 seconds at 1.5 million rows, and longer on a large cube. That is too slow to run inside a web request. A request that times out also does not stop the database from finishing the change.

Each registration has one of three states:

| State | Screen shows | Meaning |
|---|---|---|
| `pending` | **Being added — reportable within a few minutes** | Recorded. The column has not been added yet. |
| `applied` | **Reportable** | The column exists, and builds fill it. |
| `failed` | **Could not be added.** with the server's reason | The database refused the column. This usually means the row is full, for example after two registrations that each fit alone but not together. Remove a dimension to make room. |

The column is added by whichever of these runs first. Each runs under the cube's build lock, so it cannot conflict with a build:

- **The next cube build.** Every build adds pending columns before it starts, and the scheduled `rebuild-cube` job runs every 5 minutes. A refused column does not stop the build. The rest of the cube is built, and that dimension stays unfilled.
- **The `apply-custom-dimensions` job**, which runs every 15 minutes. When nothing is pending, it does one indexed read. See [[Scheduled Jobs|v2-Scheduled-Jobs]].
- **The command line.** `cmd=custom-dimension-register` adds the column immediately, because a CLI process has no request timeout. Add `--defer` to leave the work to the build or the job instead. `cmd=custom-dimension-apply` applies whatever is pending, and `cmd=custom-dimension-apply property=<id>` brings that Property's cube fully into line, drops included.

All changes waiting for one cube are applied in a single table rebuild, however many have built up.

The **Reporting cubes** screen shows a registration that is waiting or failed against its cube, under the **Custom dimensions** check.

## Reading a dimension

Once a dimension is **Reportable**, it is a dimension of its Property's reports. Its name is its cube column, `cd_<key>`, and its label is the one you registered it with, or the key when it has none.

- **Report grid:** choose it in the dimension picker, under **custom**.
- **Custom reports and funnels:** choose it in the editor's dimension pickers and filters, and as a condition of a funnel step. A custom report belongs to one Property, so its editor offers that Property's dimensions.
- **REST API:** name it in `dimensions` or `constraints`, for example `dimensions=cd_plan&constraints=cd_plan==pro`, with the Property's `propertyId` or one of its Profiles' `siteId`.

A Property that has not registered the key does not know the name, so a query of it is refused with "not a registered dimension". A user-scoped dimension also has a `cd_<key>_set_ts` column, which is not a dimension. You can also read the cube with SQL, for example:

```sql
SELECT cd_plan, COUNT(*) AS page_views
FROM owa_event_<property id>
WHERE event_type = 'page_view' AND yyyymmdd BETWEEN 20261001 AND 20261031
GROUP BY cd_plan;
```

## History is not filled automatically

A new column is empty for every row already in the cube. Builds fill it from then on.

To fill it for earlier dates, rebuild that range:

```bash
php cli.php cmd=cube-rebuild property=<id> from=20260101
```

The raw values are kept: event properties are in `owa_event_raw.params`, and user properties are on the visitor store's records. You can backfill as far back as your raw data goes. The rebuild's cost depends on how much of the cube it rewrites. See [[Reporting Cubes|v2-Reporting-Cubes]].

## User-scoped values apply to a visitor's earlier events too

A build writes each visitor's **current** value of a user property onto **every** cube row for that visitor, including events from before the value was set. A rebuild over old dates writes the value as it is at rebuild time.

The second column, `cd_<key>_set_ts`, records when the value was set, in microseconds like `ts`. To count only events that happened after the value took effect, filter on `cd_<key>_set_ts <= ts`.

## Removing a dimension

Choose **Remove** beside the dimension on the Custom Dimensions screen and confirm with **Remove dimension**, or run:

```bash
php cli.php cmd=custom-dimension-deregister property=<id> key=plan
```

The registration is deleted immediately. From then on, builds stop filling the column. The column itself, and the values in it, are dropped later:

- The command line drops it immediately unless you pass `--defer`.
- After a removal on the screen, or with `--defer`, the next cube build drops it. The `apply-custom-dimensions` job does not, because a removal leaves nothing pending for it to find.

Dropping the column loses only values that can be rebuilt. The originals stay in raw, so registering the key again and rebuilding the range restores them.
