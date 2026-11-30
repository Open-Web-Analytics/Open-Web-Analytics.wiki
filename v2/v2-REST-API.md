> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[REST API|REST-API]].

OWA's REST API answers under `api/` in the install's directory. It lists and adds Observation Profiles and users, reads result sets of report data, and serves the notifications, realtime and recording data OWA's own screens use. It is served by servers whose [[role|v2-Server-Roles]] is `full` or `api`.

## Addressing a route

A route is a module, a version and a name, such as `base/v1/sites`. Three URL forms reach it:

| Form | Example |
|---|---|
| Path | `https://owa.example.com/api/base/v1/sites` |
| `rest_params` | `https://owa.example.com/api/index.php?owa_rest_params=base/v1/sites` |
| Separate parameters | `https://owa.example.com/api/index.php?owa_module=base&owa_version=v1&owa_do=sites` |

The path form needs the rewrite rule in OWA's own `.htaccess`, which turns `api/<path>` into `api/index.php?owa_rest_params=<path>`. On a server that does not read `.htaccess`, use one of the other two.

Path segments after the route name fill the route's parameters in order: `api/base/v1/users/<user_id>` is the same request as `api/base/v1/users?user_id=<user_id>`. A segment past the route's parameters, such as `api/base/v1/sites/x`, names no route and answers 401. A trailing slash names nothing.

## Parameters

- Every parameter can be written with or without the `owa_` prefix: `owa_siteId` and `siteId` are the same parameter. When a request carries both spellings, the prefixed one is used.
- `GET` and `HEAD` read the query string. A `HEAD` request is answered by the route's `GET`. `POST` reads the query string and a form-encoded body (`application/x-www-form-urlencoded` or `multipart/form-data`). `DELETE` reads the query string and a URL-encoded body.
- A JSON request body is not read.
- Each route takes the parameters in its table under [Routes](#routes), and every route also takes `module`, `version`, `do`, `rest_params` and `nonce`. A parameter the route does not take, or a value of a form the parameter does not take, is refused with a **400** before the route acts. The answer's `error` names each refused parameter and what it takes.
- Parameter values are stripped of HTML tags on arrival: a `<` followed by a letter, `/`, `!` or `?`, to the next `>`, and comments. Any other `<`, as in `pageViews<5`, is kept.

## Authentication

A request signs in with an [[application password|v2-Application-Passwords]] in the `Authorization` header, as a Bearer token or HTTP Basic auth:

```bash
curl -H "Authorization: Bearer <password>" \
  "https://owa.example.com/api/base/v1/sites"
```

A **Read only** password allows `GET` and `HEAD` requests; a **Read and write** one allows every method. Either acts with the user's capabilities, which each route checks.

| Credential | Accepted by | Notes |
|---|---|---|
| Application password, in `Authorization` | Every route | See [Application passwords](#application-passwords) below. Users make them on the [[Application Passwords\|v2-Application-Passwords]] screen |
| Signed-in session cookie | Every route | Also needs a `nonce` minted for that route and method. OWA's own screens use this; a script should use an application password |
| `overlayToken` | `reports` and `domstreams` only | A short-lived token in the URL of a heatmap or recording overlay, bound to one user and one resource |
| API key or signature (`apiKey`, `signature`, `X-API-KEY`, `X-SIGNATURE`) | None | Refused with a **401** that says so, even beside a valid credential |

### Application passwords

Besides a Bearer token, as above, an application password can be sent as HTTP Basic auth with the user's user name, as `curl -u` sends it:

```bash
curl -u "<user name>:<password>" \
  "https://owa.example.com/api/base/v1/sites"
```

With Basic auth, the user name must be the password's owner.

Only the `Authorization` header is read. A password sent in any other parameter or header is not recognised, and one sent as `apiKey` or `X-API-KEY` is refused as an API key. The next and previous page links in a paged result carry no credential: send the header on each request.

#### When a request is refused

A request whose `Authorization` header carries an application password either authenticates with it or gets a **401**. It does not fall back to a signed-in session. It is refused when:

- application passwords are turned off (`app_passwords_enabled`)
- the request did not arrive over HTTPS and `app_passwords_require_https` is on
- the password is wrong or has been revoked
- Basic auth names a user other than the password's owner
- the password is read only and the request is not a `GET` or `HEAD`
- its user has been deleted

A Basic auth header whose password is not shaped like an application password, such as one sent for site-wide HTTP Basic auth, is ignored.

#### HTTPS behind a proxy

OWA counts a request as HTTPS when PHP sees `HTTPS=on` or `SERVER_PORT` 443, or the proxy in front sends `X-Forwarded-Proto: https` or `X-Forwarded-Port: 443`. Behind a proxy that terminates TLS and sends none of these, every application password is refused until the proxy sends one.

On a development install without TLS, turn off `app_passwords_require_https`.

#### The Authorization header has to reach PHP

Apache running PHP through PHP-FPM (`mod_proxy_fcgi`), FastCGI or CGI does not pass the `Authorization` header to PHP by default, and every request then gets a 401 as if the password were wrong. OWA's own `.htaccess` passes it on:

```apache
<IfModule mod_setenvif.c>
    SetEnvIfNoCase ^Authorization$ "(.+)" HTTP_AUTHORIZATION=$1
</IfModule>
```

That needs Apache to read `.htaccess`, with `AllowOverride AuthConfig FileInfo` or `All`; see [[Technical Requirements|v2-Technical-Requirements#web-server]]. An install that does not use `.htaccess` (`AllowOverride None`) needs that line, or this one, in the server or virtual host configuration:

```apache
# Apache 2.4.13 or later
CGIPassAuth On
```

OWA reads the header from `HTTP_AUTHORIZATION`, `REDIRECT_HTTP_AUTHORIZATION`, or, for Basic auth a server has already parsed, `PHP_AUTH_USER` and `PHP_AUTH_PW`. nginx passes it to PHP-FPM without any setting.

## Routes

Modules register routes with `registerRestApiRoute()` in their `registerApiMethods()`. OWA ships these:

| Method | Route | Capability | Success | Does |
|---|---|---|---|---|
| `GET` | `base/v1/sites` | `view_site_list` | 200 | Lists the Observation Profiles the user may see |
| `POST` | `base/v1/sites` | `edit_sites`; `create_properties` when it makes a Property | 201 | Adds an Observation Profile |
| `GET` | `base/v1/users` | `edit_users` | 200 | Lists users |
| `POST` | `base/v1/users` | `edit_users` | 201 | Adds a user and emails them an invitation |
| `DELETE` | `base/v1/users/<user_id>` | `edit_users` | 202 | Deletes a user |
| `POST` | `base/v1/siteUsers` | `edit_sites` | 201, or 200 when the user had access | Gives a user access to a Profile |
| `GET` | `base/v1/reports` | `view_reports` | 200 | A result set. See [[Reporting API\|v2-Reporting-API]] |
| `GET` | `base/v1/realtime` | `view_reports` | 200 | A Property's last thirty minutes |
| `GET` | `base/v1/notifications` | `view_site_list` | 200 | The user's notifications |
| `POST` | `base/v1/notifications/<notificationId>` | `view_site_list` | 202 | Marks a notification read |
| `DELETE` | `base/v1/notifications/<notificationId>` | `view_site_list` | 202 | Dismisses a notification |
| `GET` | `base/v1/retentionPreview` | `edit_settings` | 200 | What a change to the data retention windows would do |
| `GET` | `domstream/v1/domstreams` | `view_reports` | 200 | One session recording's samples. Registered by the Domstream module |

An `OPTIONS` request to any route is a CORS preflight, answered without authentication.

### `GET base/v1/sites`

The Observation Profiles the user may see: every live one for an administrator, else those of the Properties the user has been given. Archived Profiles are not listed. "Site" here means an Observation Profile; see [[Organizations, Properties and Profiles|v2-Organizations-Properties-and-Profiles]].

`data` is an object keyed by each Profile's `site_id`. Each entry holds the Profile's columns (`site_id`, `name`, `domain`, `description`, `property_id`, `site_family` and the rest) and `property_name`, the name of its Property. `property_name` is always present, and empty when the Profile has no Property.

### `POST base/v1/sites`

<!-- BEGIN GENERATED: rest-post-base-v1-sites -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `domain` | `<url>` |  | Required for a web Profile. Its domain: an http:// or https:// prefix and trailing slashes are dropped, and a port or a path is kept. |
| `propertyId` | An existing Property's id. |  | The Property to add the Profile to. Without it, the live Property with the same domain, else a new one. |
| `name` | Text. |  | Required when a new Property is made: its name. |
| `streamType` | One of `web`, `app`. | `web` | What the Profile observes. |
| `appId` | `<id>` |  | Required for an app Profile: its bundle ID or package name. |
| `description` | Text. |  | Stored on the Profile. |
| `site_family` | Text. |  | Stored on the Profile. |

<!-- END GENERATED: rest-post-base-v1-sites -->

The Profile is named "Observation Profile" and a number. `data` is the new Profile's row. A new web Profile's tracking bundle is published at once. When no Profile was made, the answer is a 422, `The Observation Profile could not be added.` A `propertyId` naming an archived Property is refused with a 422, `That Property is archived. Restore it first, or add the Profile to another Property.`

### `GET base/v1/users`

`data` is a list of users, each as `{ "properties": { "<column>": { "value": … } } }`. The columns are `id`, `user_id`, `role`, `organization_id`, `real_name`, `email_address`, `creation_date` and `last_update_date`. Passwords and passkeys are never sent.

### `POST base/v1/users`

<!-- BEGIN GENERATED: rest-post-base-v1-users -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `user_id` | `<user id>` | Required | The new user's user name. Not in use by another user, and only of the characters a user name allows. |
| `email_address` | An email address. | Required | Where the invitation is sent. Not in use by another user. |
| `role` | One of `admin`, `analyst`, `viewer`. | Required | A role named in the capabilities setting, other than everyone. |
| `real_name` | Text. |  | The user's name. |

<!-- END GENERATED: rest-post-base-v1-users -->

A `user_id` or `email_address` another user has is refused with a 422. The new account has no password. OWA emails the user a link to set one. When the account cannot be created, the request is refused with `The user was not added. The error log says why.` `data` holds `user_id`, `email_address`, `real_name`, `role` and `invitation_sent`, which is `false` when the email could not be sent.

### `DELETE base/v1/users/<user_id>`

<!-- BEGIN GENERATED: rest-delete-base-v1-users -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `user_id` | `<user id>` | Required | The user to delete. Also the path segment: `base/v1/users/<user_id>`. |

<!-- END GENERATED: rest-delete-base-v1-users -->

Deletes the user, their access to Profiles, their application passwords, notifications and favourites. The reports they shared pass to the user deleting them; their other reports are deleted.

| Answer | When |
|---|---|
| 202 | The user was deleted |
| 404 | No user has that user name |
| 422 | The user is the caller, `You cannot delete your own account.`, or the only admin account, `The only admin account cannot be deleted. Give another user the admin role first.` |
| 500 | The database did not delete the user: `The user was not deleted. The error log says why.` |

### `POST base/v1/siteUsers`

<!-- BEGIN GENERATED: rest-post-base-v1-siteusers -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `siteId` | An existing Profile's site id. | Required | The Profile to give the user access to. A grant on one Profile of a Property is a grant on the Property. |
| `user_id` | An existing user's user id. | Required | The user given access. |

<!-- END GENERATED: rest-post-base-v1-siteusers -->

`data` holds `site` and `allowed_user`. The answer is 201 when the access is given, and 200 when the user had it already; either way the user has one grant for the Profile. An archived Profile is refused with a 422, `Profile <siteId> is archived.`

### `GET base/v1/reports`

A result set: metrics by dimensions over a date range, read from a Property's reporting cube. Every parameter is on [[Reporting API|v2-Reporting-API]].

The request must name its Property: `propertyId`, or `siteId` for a Profile's Property. Naming neither is refused with a 422, `Name the Property with propertyId, or a Profile with siteId.`, whoever asks. The REST API never reads or writes the last-Property cookie (`lpr`) the report screens use.

`api/base/v1/reports/<name>`, or a `report_name` parameter, is refused with a 400: `report_name is not supported. Ask for metrics and dimensions instead.`

<!-- BEGIN GENERATED: rest-get-base-v1-reports -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `propertyId` | An existing Property's id. |  | The Property the report is of. Required unless siteId is given. |
| `siteId` | An existing Profile's site id. |  | One of the Property's Profiles, to report on it alone. Names the Property when propertyId is not given. |
| `metrics` | `<metric>[,<metric>...]` | Required | The metrics, separated by commas. |
| `dimensions` | `<dimension>[,<dimension>...]` |  | The dimensions to break the metrics down by, separated by commas. |
| `period` | One of `today`, `yesterday`, `this_week`, `last_seven_days`, `last_week`, `last_28_days`, `last_thirty_days`, `this_month`, `last_month`, `last_90_days`, `quarter_to_date`, `this_year`, `last_year`, `date_range`. |  | The reporting period: today when neither it nor dates are given; date_range with startDate and endDate. |
| `startDate` | A date, yyyymmdd. |  | The first day, with endDate. |
| `endDate` | A date, yyyymmdd. Not before `startDate=`. |  | The last day, with startDate. |
| `startTime` | A whole number of at least 0. |  | The start of a time range in Unix time, with endTime, in place of dates. |
| `endTime` | A whole number of at least 0. |  | The end of a time range in Unix time, with startTime. |
| `constraints` | Text. |  | Conditions on dimensions and metrics, separated by commas. |
| `segment` | Text. |  | A segment, written out as constraints. |
| `sort` | Text. |  | The sort order: names separated by commas, each followed by - for descending. |
| `page` | A whole number of at least 1. |  | The page of rows. |
| `resultsPerPage` | A whole number from 1 to 1000. |  | Rows per page. |
| `compare` | One of `previous_period`, `previous_period_dow`, `previous_year`, `previous_year_dow`, `date_range`. |  | A period to compare with; date_range with compareStartDate and compareEndDate. |
| `compareStartDate` | A date, yyyymmdd. |  | The comparison's first day, with compare=date_range. |
| `compareEndDate` | A date, yyyymmdd. Not before `compareStartDate=`. |  | The comparison's last day, with compare=date_range. |
| `rowValues` | `<json>` |  | A JSON object of dimension name to a list of its values: only those rows, at most 25 values a dimension. |
| `overlayToken` | `<token>` |  | The credential of a heatmap overlay's link. |

Also accepted and not read: `format`. Sent by OWA's report widgets and heatmap overlay. Every answer is JSON.

<!-- END GENERATED: rest-get-base-v1-reports -->

### `GET base/v1/realtime`

<!-- BEGIN GENERATED: rest-get-base-v1-realtime -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `propertyId` | An existing Property's id. |  | The Property. Required unless siteId is given. |
| `siteId` | An existing Profile's site id. |  | A Profile, naming its Property in place of propertyId. |
| `visitorId` | A visitor id is a whole number. |  | One visitor's events in the window, instead of the summary. |

<!-- END GENERATED: rest-get-base-v1-realtime -->

Naming neither `propertyId` nor `siteId` is refused with the same 422 as `reports`.

Read from incoming events. It answers before a Property's first cube build. The summary holds `window` (`start`, `end`, `minutes`, 30, and `recentMinutes`, 5), `activeUsers` (`window`, the visitors in the window, and `recent`, those in its last `recentMinutes`), `perMinute`, `pages`, `events`, `goals`, `sources`, `countries`, `located`, `devices`, `recent` and `queued`, which is `true` when beacons are queued rather than written as they arrive. With `visitorId`, `data` is `{ "visitor": …, "events": [ … ] }`.

### `GET base/v1/notifications`

`data` is `{ "notifications": [ … ] }`, at most 1,000, each with `id`, `read`, `type`, `severity` (`info`, `warning`, `security` or `critical`; empty on a release announcement), `title`, `excerpt`, `url` and `published_at` (Unix time). Read notifications stay in the list until dismissed.

### `POST` and `DELETE base/v1/notifications/<notificationId>`

`POST` marks the notification read; `DELETE` dismisses it. Each acts on the signed-in user's copy only. A notification that does not exist, or is addressed to another user, answers 404 and changes nothing.

`POST`:

<!-- BEGIN GENERATED: rest-post-base-v1-notifications -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `notificationId` | A notification id is a whole number. | Required | The notification to mark read. Also the path segment: `base/v1/notifications/<notificationId>`. |

<!-- END GENERATED: rest-post-base-v1-notifications -->

`DELETE`:

<!-- BEGIN GENERATED: rest-delete-base-v1-notifications -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `notificationId` | A notification id is a whole number. | Required | The notification to dismiss. Also the path segment: `base/v1/notifications/<notificationId>`. |

<!-- END GENERATED: rest-delete-base-v1-notifications -->

### `GET base/v1/retentionPreview`

The confirmation the **Data retention** screens show before a save. The parameters are the proposed windows in months: `raw` and `cube_default` for the install's page, `property_id` with `cube` or `cube_inherit` for a Property's.

<!-- BEGIN GENERATED: rest-get-base-v1-retentionpreview -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `raw` | A whole number from 1 to 1200. Empty: keep everything. |  | The install's proposed event-data window. |
| `cube_default` | A whole number from 1 to 1200. Empty: same as event data. |  | The install's proposed reporting window. |
| `property_id` | An existing Property's id. |  | The Property whose reporting window is proposed, with cube or cube_inherit. |
| `cube` | A whole number from 1 to 1200. Empty: same as event data. |  | property_id's proposed reporting window. |
| `cube_inherit` | `1`, `true` or `yes` for on; `0`, `false` or `no` for off. |  | property_id goes back to the install's reporting window. |

<!-- END GENERATED: rest-get-base-v1-retentionpreview -->

`data` is `{ "preview": { "needed": …, "tone": …, "title": …, "paragraphs": [ … ], "proceed": … } }`. With `needed` false, the change needs no confirmation and the other keys are absent. See [[Data Retention|v2-Data-Retention]].

### `GET domstream/v1/domstreams`

<!-- BEGIN GENERATED: rest-get-domstream-v1-domstreams -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `siteId` | An existing Profile's site id. | Required | The Profile the recording was made on. |
| `recording_id` | A recording id is a whole number. | Required | The recording. |
| `propertyId` | An existing Property's id. |  | siteId's Property. A Profile of another Property is refused. |
| `overlayToken` | `<token>` |  | The credential of a recording player's link. |

Also accepted and not read: `period`, `startDate`, `endDate`, `startTime`, `endTime`, `compare`, `compareStartDate`, `compareEndDate`. Carried by the recording player's link, with the report's period.

<!-- END GENERATED: rest-get-domstream-v1-domstreams -->

`data` holds `recording_id`, `viewport_w`, `viewport_h`, `samples`, in recorded order, and `truncated`. At most 50,000 samples are sent; `truncated` is `true` when the recording has more. An unknown recording answers with no samples. A recording has at most 3,600 chunks and lasts at most an hour: a chunk past either is not stored.

## Responses

Every response is JSON, sent with `Content-Type: application/json` and `Cache-Control: max-age=0`:

```json
{
    "requestId": "4611686018427387904",
    "httpResponse": { "status_code": 200 },
    "error": [],
    "data": { … }
}
```

| Field | |
|---|---|
| `requestId` | A random number identifying this request, as a string |
| `httpResponse.status_code` | The HTTP status |
| `error` | The errors, empty on success. A refusal adds `{ "headline": …, "msg": … }`; failed validation adds an object of parameter name => message |
| `data` | The route's answer; `null` when it has none |

A `GET base/v1/reports` request that is well formed but cannot be run carries its reasons in `data.request_errors` rather than in `error`. See [[Reporting API|v2-Reporting-API#errors]].

## Status codes

| Status | When | `error` holds |
|---|---|---|
| 200, 201, 202 | Success, as listed under [Routes](#routes). A `GET` answers 200 | Nothing |
| 400 | The request names no route | "Bad request." / "The request names no route." |
| 400 | A parameter the route does not take, or a value of a form the parameter does not take, such as a missing required parameter | "Bad request." / "A parameter is not one this route takes.", and an object of parameter name => message |
| 401 | No credential, a wrong one, a route that does not exist, a write with a read-only password, or a session-cookie request without a valid `nonce` | "Not authenticated." / "Check the API credentials or this user's permissions." |
| 401 | The request carries an API key or signature | "Not authenticated." / "API keys and request signatures are no longer accepted. Send an application password in the Authorization header instead." |
| 403 | A signed-in caller whose role lacks the route's capability, or access to the Property | "Error" / "Your account does not have access to this page.", with what was refused as its detail |
| 404 | `POST` or `DELETE notifications/<notificationId>` of a notification that does not exist or is another user's; `DELETE users/<user_id>` of no user | "Not found." / "There is no notification with that id for this user.", or the message under `user_id` |
| 409 | `reports`: the Property has no reporting cube yet | Nothing; `data.notReady` says why |
| 422 | A value the route's rules refuse, such as a user name in use, half a date range, an archived Property or Profile, or deleting yourself; `reports` or `realtime` naming neither `propertyId` nor `siteId`; a result set request that cannot be run; `POST sites` that made no Profile | The validation messages, "Name the Property with propertyId, or a Profile with siteId.", nothing with `data.request_errors`, or "The Observation Profile could not be added." |
| 500 | `DELETE users/<user_id>`: the database did not delete the user | The message under `user_id` |
| 503 | A schema update is pending | "Cannot perform action. OWA Updates required." |
| 503 | `reports`: the database refused a statement, or stopped one at the time limit | Nothing; `data.unavailable` says why |

An unknown route answers exactly as a failed sign-in does. To clear the 503 for a pending schema update, run the update; see [[Updating|v2-Updating]].

## CORS

A browser request from another origin is allowed only from the domain of a live web Observation Profile, or a subdomain of it, over `http` or `https`. `www.example.com` and `example.com` count as one domain. The port is not compared. The answer then carries `Access-Control-Allow-Origin` with the request's origin. No answer carries `Access-Control-Allow-Credentials`. Every answer carries `Vary: Origin`.

| Request | Signed in by the session cookie |
|---|---|
| No `Origin`, or the origin the request was made to (its scheme, `Host` and port), and no `Sec-Fetch-Site` or `same-origin` | Yes |
| Any other | No: it answers as a request with no session, a **401** where the route needs a user |

An application password and an `overlayToken` sign in from any origin.

A preflight allows the methods `GET, POST, DELETE, OPTIONS` and the headers `Authorization, X-API-KEY, X-SIGNATURE, Content-Type`, for 600 seconds. A request sending either key header gets the 401 that names their replacement.

See also [[Reporting API|v2-Reporting-API]] · [[Application Passwords|v2-Application-Passwords]] · [[Server Roles|v2-Server-Roles]]

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| API key in `owa_apiKey` or `X-API-KEY`, with a signature | Refused. Use an [[application password\|v2-Application-Passwords]] |
| `requestID` in the response | `requestId` |
| Named reports under `reports/<report_name>` (`latest_visits`, `visit`, `latest_actions`, `clickstream`, `transactions`, `transaction`, `transaction_items`) | Refused. Request a result set with the dimensions you need |
| JSONP | Not offered. Responses are JSON |
| `segment=id::<n>` | Refused. A segment is written out as constraints; see [[Reporting API\|v2-Reporting-API#segments]] |
