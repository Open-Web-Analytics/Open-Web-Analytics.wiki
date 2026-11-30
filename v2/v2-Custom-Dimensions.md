> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Home]].

A custom dimension is a value your site sets on its events or visitors, such as a subscription plan or an account tier, registered on a Property so its reports can group and filter by it. OWA stores every custom value the tracker sends; registering one makes it reportable.

Registrations belong to a Property. Two Properties can use the same name to mean different things.

## Sending a value

| Scope | Set with | Describes |
|---|---|---|
| `event` | `setEventProperty( name, value )` | One thing that happened |
| `user` | `setUserProperty( name, value )` | The visitor. OWA keeps the latest value on the visitor's record |

```javascript
owa_cmds.push( ['setEventProperty', 'plan', 'pro'] );
owa_cmds.push( ['setUserProperty', 'account_tier', 3] );
```

Both attach the value to every event the tracker sends from that page. Set it again on each page. A name starts with a letter and has up to 40 letters, digits and underscores; the tracker ignores any other name. See [[Javascript Tracker|v2-Javascript-Tracker#seteventproperty]] and [[Event Properties|v2-Event-Properties#custom-properties]].

## The Custom Dimensions screen

**Settings → Property → Custom dimensions** lists the Property's registered dimensions.

![The Custom Dimensions screen with one dimension reportable and one being added](images/v2/custom-dimensions/list.png)

| Column or control | What it shows or does |
|---|---|
| **Register New Custom Dimension** | Opens the form below. Shown while the Property has room for another |
| **Name**, **Label**, **Scope**, **Type** | As registered |
| **Status** | **Reportable**: in reports. **Being added — reportable within a few minutes**: the next cube build adds it. **Could not be added.**, with the database's reason: usually the Property has no room left; remove a dimension to make room |
| **Remove** | Asks first, then removes the dimension. See [Removing a dimension](#removing-a-dimension) |
| *n* **of** *capacity* **used.** | How many the Property has, of the most it can have. On some database servers the most is fewer than the usual 20; the line then gives both numbers |

A Property that has not collected anything yet shows **This Property has not collected anything yet.** and offers no form.

## Registering a dimension

![The New Custom Dimension form](images/v2/custom-dimensions/register.png)

| Control | What it does |
|---|---|
| **Name** | The name exactly as the tracker sets it: for `setEventProperty('plan', …)`, `plan`. `Plan` and `plan` are the same name |
| **Label** | What reports call it. Defaults to the name |
| **Scope** | `event` or `user`. It must match the method your site uses |
| **Type** | `string`, `integer` or `decimal`. A value that will not convert is stored as empty. The type cannot be changed later: remove the dimension and register it again |
| **Register Custom Dimension** | Registers it. A name the form refuses is named beside **Name**, with the reason, and what you typed is kept |

A registered dimension cannot be edited.

### Limits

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

## In reports

Once a dimension is **Reportable**, it is a dimension of its Property's reports:

- In a report's table, choose it in the [[field chooser|v2-Reports#the-field-chooser]], under **Custom**.
- In the [[custom report and funnel editors|v2-Custom-Reports]], choose it as a dimension or a filter, or as a condition of a funnel step.
- In the [[REST API|v2-Reporting-API]], name it `cd_<name>`, such as `cd_plan`.

### Earlier events

A new dimension is filled in for events from the time it is added. To fill it for earlier dates, rebuild the cube for that range:

```bash
php cli.php cmd=cube-rebuild property=<id> from=20260101
```

The values are kept from the moment they are sent, so you can rebuild as far back as your event data goes. See [[Reporting Cubes|v2-Reporting-Cubes]].

A `user` dimension carries the visitor's **current** value onto every one of their events, including events from before the value was set.

## Removing a dimension

Select **Remove** beside the dimension and confirm with **Remove dimension**. The dimension leaves the reports at once, and its values leave the cube at the next build. The values your site sent are kept: register the name again and rebuild to bring them back.

## From the command line

```bash
php cli.php cmd=custom-dimension-register property=<id> key=plan scope=user
php cli.php cmd=custom-dimension-register property=<id> key=tier scope=event type=integer
php cli.php cmd=custom-dimension-register property=<id> key=plan,tier,region scope=event
php cli.php cmd=custom-dimension-list property=<id>
php cli.php cmd=custom-dimension-deregister property=<id> key=plan
```

The command line adds or drops the cube column at once; `--defer` leaves it to the next cube build. `cmd=custom-dimension-apply` applies whatever is waiting. Several keys in one `key=a,b,c` are added together, in one rebuild of the cube table. See [[Command Line Interface|v2-Command-Line-Interface]].

## Roles and Permissions

The screen is for administrators, and so are the commands. See [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| `setCustomVar( slot, name, value, scope )` | `setUserProperty( name, value )` for the `visitor` scope, `setEventProperty( name, value )` for every other. There are no slots |
