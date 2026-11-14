> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Configuration|Configuration]].

OWA gives every tracking request a **spam score**, the way a mail server scores a message. Each rule the request meets adds its points, and the score is the sum. A request whose score reaches the **spam threshold** is **blocked**: none of its events are recorded.

Spam detection replaces 1.x's **Log Requests From Known Robots** (`log_robots`). See [Upgrading from 1.x](#upgrading-from-1x).

## Settings

Both settings are install-wide, under **Settings → Server configuration → General → Tracking Request Processing**.

| Setting | Values | Default |
|---|---|---|
| **Spam Detection** (`spam_detection`) | **Normal**: blocks requests whose user agent names a robot or crawler. **Strict**: also checks that a request looks like it came from the browser it claims to be, from a page of your site, with an ordinary URL. | Normal |
| **Spam Threshold** (`spam_threshold`) | A number of at least 0.1, with at most one decimal place. A request whose score reaches it is blocked. **Blank** blocks nothing; every request is still scored. | 5.0 |

**Normal with a threshold of 5.0 blocks the same requests 1.x blocked** with `log_robots` off.

**A blank threshold also stops Normal's robot blocking.** To watch what Strict would block before you turn blocking on for it, set Strict, leave the threshold at 5.0, and set it blank only if you must. With a blank threshold, the robots Normal blocks are recorded too, and stay in your reports until you delete them.

## What is stored

Every recorded event carries the score of the request it came in, in two columns of `owa_event_raw`. Reports do not read them; the cube does not copy them.

| Column | Holds |
|---|---|
| `spam_score` | The score, such as `7.5`. `0.0` when no rule fired. NULL on rows stored before 2.0 scored requests. |
| `spam_rules` | The rules that fired and their points, highest first, as `NAME=points` separated by spaces. Empty when none fired. |

A request that is blocked writes no rows. It is counted in `owa_spam_block`, one row per day, Profile and rule, plus a row named `*` for the total. That table is never pruned.

The **System Health** screen (**Settings → Server configuration → System health**) shows a **Blocked as spam** finding under **Tracker ingest** when anything was blocked today or yesterday: the total, and the count for each rule. It is informational, not a warning.

To see what a threshold would block before you set it, ask `owa_event_raw`:

```sql
SELECT spam_rules, COUNT(*) FROM owa_event_raw
 WHERE yyyymmdd >= 20261101 AND spam_score >= 5.0
 GROUP BY spam_rules ORDER BY 2 DESC;
```

## What is not scored

These requests are refused before scoring, are not spam, and are not counted in `owa_spam_block`:

- requests from a user excluded from tracking;
- requests from an excluded IP address;
- requests for a site ID the install does not have.

## Requests must reach OWA as the browser sent them

Strict reads the headers of the request to `log.php`. A proxy, CDN or cache in front of OWA that drops or rewrites request headers can make real visitors score points. Varnish, for example, rewrites some request headers on a request it fetches for its cache.

Before you choose Strict behind such a layer, pass `log.php` through it unchanged, then check `spam_score` and `spam_rules` on your own visits.

## Queued beacons

With `OWA_QUEUE_TRACKING_EVENTS` set, or on a collector, the headers travel with each beacon in the queue, and scoring happens when the queue is drained. A drain writes its counts to `owa_spam_block` once per run.

## For developers

A level's sets go through the `spam_rule_sets` filter before they run:

```php
CoreAPI::filter( 'spam_rule_sets', $sets, $level )
```

`$sets` is set name => list of rule class names, for the level being scored (`normal` or `strict`). Whatever the filter returns is what runs. Drop a set to stop its rules, or add one of your module's own.

A rule is a class extending `OWA\Module\Base\Classes\Spam\Rule`, with:

| Constant or method | |
|---|---|
| `NAME` | Upper case, as it appears in `spam_rules` and `owa_spam_block` |
| `SET` | The set it belongs to |
| `POINTS` | One decimal place; may be negative |
| `test( $event, array $headers )` | `true` when the request meets the rule. `$event` has the derived properties on it (geolocation, the parsed agent, the page's host); `$headers` has the request's headers, lower-case names, `''` for one the request did not carry. |

The shipped sets and the sets each level runs are defined in `Spam\RuleSets`.

## Upgrading from 1.x

| 1.x | 2.0 |
|---|---|
| **Log Requests From Known Robots** (`log_robots`) off | Spam Detection **Normal**, threshold **5.0**: the same robots are blocked |
| `log_robots` on | Spam Threshold **blank**: nothing is blocked. The update sets it and removes `log_robots`. |
| The `is_robot` property | Removed. A request is scored instead; see [What is stored](#what-is-stored). |
