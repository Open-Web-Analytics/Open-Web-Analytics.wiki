> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[Configuration|Configuration]].

OWA gives every tracking request a **spam score**: each rule the request meets adds its points. A request whose score reaches the **spam threshold** is blocked, and none of its events are recorded.

## Settings

Both settings are install-wide, under **Tracking Request Processing** on **Settings → Server configuration → General**.

![The Spam Detection and Spam Threshold settings](images/v2/spam-detection/settings.png)

| Setting | What it does | Default |
|---|---|---|
| **Spam Detection** | **Normal** blocks requests whose user agent names a robot or crawler. **Strict** also checks that a request looks like it came from the browser it claims to be, from a page of your site, with an ordinary URL | **Normal** |
| **Spam Threshold** | The score at which a request is blocked. Blank blocks nothing, and every request is still scored | 5 |

**A blank threshold also turns off Normal's robot blocking.** The robots are then recorded, and stay in your reports until you delete them.

## Blocked Requests on System Health

When anything was blocked today or yesterday, **Settings → Server configuration → System health** shows **Blocked as spam** under **Tracker ingest**: the number of blocked beacons, and how many met each rule.

![Tracker ingest on System health, with the beacons blocked as spam by rule](images/v2/spam-detection/system-health.png)

## The Rules

| Rule | Level | Points | The request |
|---|---|---|---|
| `UA_ROBOT_TOKEN` | Normal | 5.0 | Has a user agent that names a robot, a crawler or an HTTP library, such as `curl` |
| `UA_PARSER_SPIDER` | Normal | 5.0 | Has a user agent the user-agent patterns identify as a crawler |
| `NO_FETCH_METADATA` | Strict | 5.0 | Claims a browser that sends `Sec-Fetch-Mode`, and has none |
| `NO_CLIENT_HINTS` | Strict | 2.5 | Claims Chrome, Edge, Opera, Samsung Internet or Android WebView, and has no `Sec-CH-UA` |
| `CH_PLATFORM_MISMATCH` | Strict | 3.0 | Has a `Sec-CH-UA-Platform` that names a different operating system from the user agent |
| `CH_INVALID_VALUE` | Strict | 3.0 | Has a client hint with a value no browser sends |
| `CH_MOBILE_MISMATCH` | Strict | 2.0 | Has a `Sec-CH-UA-Mobile` that disagrees with the user agent |
| `UA_MALFORMED` | Strict | 3.0 | Has a user agent that is a bare word, is quoted, or claims a browser without starting `Mozilla/5.0 (` |
| `ACCEPT_ENCODING_NOT_BROWSER` | Strict | 2.0 | Claims a browser, and has an `Accept-Encoding` no browser sends |
| `NO_ACCEPT_LANGUAGE` | Strict | 1.0 | Claims a browser, and has no `Accept-Language` |
| `GHOST_PAGE_HOST` | Strict | 5.0 | Names a page that is not on the Profile's domain or a subdomain of it. Not checked for a Profile with no domain |
| `REFERER_MISMATCH` | Strict | 3.0 | Has a `Referer` whose host is not the page's |
| `NO_PAGE_LOCATION` | Strict | 5.0 | Is a built-in event with no page URL |
| `NO_REFERER` | Strict | 1.0 | Has no `Referer` |
| `QUERY_ATTACK_PAYLOAD` | Strict | 5.0 | Has a page URL or referrer carrying an SQL, script, path traversal or template injection payload |
| `QUERY_ENCODING_LOOP` | Strict | 3.0 | Has a page URL or referrer value percent-encoded three or more times over |
| `QUERY_LONG` | Strict | 1.0 | Has a page URL query string of 201 to 500 characters |
| `QUERY_VERY_LONG` | Strict | 2.0 | Has a page URL query string over 500 characters |

Requests from an excluded IP address, and requests for a site ID the installation does not have, are refused before they are scored and are not counted as spam.

### Behind a Proxy or CDN

Strict reads the headers of the request to `log.php`. A proxy, CDN or cache in front of OWA that drops or rewrites request headers can make real visitors score points; Varnish, for example, rewrites `Accept-Encoding`. Configure it to pass `log.php` requests through unchanged before you choose Strict, then check the scores of your own visits.

With queued beacons (`OWA_QUEUE_TRACKING_EVENTS`, or a collector), the headers travel with each beacon and the request is scored when the queue is drained.

## Roles and Permissions

| To | Who |
|---|---|
| Change **Spam Detection** and **Spam Threshold** | Administrators |
| See the blocked requests on **System health** | Administrators |

The roles are on [[User Permissions|v2-User-Permissions]].

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| **Log Requests From Known Robots** (`log_robots`) off | **Normal**, threshold **5**: the same robots are blocked |
| `log_robots` on | Threshold blank: nothing is blocked. The update sets it and removes `log_robots` |
| The `is_robot` property | Removed. Each request is scored instead |
