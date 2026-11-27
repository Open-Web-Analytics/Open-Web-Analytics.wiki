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
| Application password, in `Authorization` | Every route | See [[Application Passwords\|v2-Application-Passwords]] for HTTPS, proxies and getting the header to PHP |
| Signed-in session cookie | Every route | Also needs a `nonce` minted for that route and method. OWA's own screens use this; a script should use an application password |
| `overlayToken` | `reports` and `domstreams` only | A short-lived token in the URL of a heatmap or recording overlay, bound to one user and one resource |
| API key or signature (`apiKey`, `signature`, `X-API-KEY`, `X-SIGNATURE`) | None | Refused with a **401** that says so, even beside a valid credential |

## Routes

Modules register routes with `registerRestApiRoute()` in their `registerApiMethods()`. OWA ships these:

| Method | Route | Capability | Success | Does |
|---|---|---|---|---|
| `GET` | `base/v1/sites` | `view_site_list` | 200 | Lists the Observation Profiles the user may see |
| `POST` | `base/v1/sites` | `edit_sites`; `create_properties` when it makes a Property | 201 | Adds an Observation Profile |
| `GET` | `base/v1/users` | `edit_users` | 200 | Lists users |
| `POST` | `base/v1/users` | `edit_users` | 201 | Adds a user and emails them an invitation |
| `DELETE` | `base/v1/users/<user_id>` | `edit_users` | 202 | Deletes a user |
| `POST` | `base/v1/siteUsers` | `edit_sites` | 201 | Gives a user access to a Profile |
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

| Parameter | |
|---|---|
| `domain` | **Required** for a web Profile. A scheme or path given with it is dropped |
| `propertyId` | The Property to add the Profile to. Without it, a new Property is made for the Profile |
| `name` | **Required** without `propertyId`: the new Property's name. The Profile is named "Observation Profile" and a number |
| `description`, `site_family` | Stored on the Profile |
| `streamType` | `web` (the default) or `app` |
| `appId` | **Required** for an `app` Profile: its bundle ID or package name |

`data` is the new Profile's row. A new web Profile's tracking bundle is published at once. When no Profile was made, the answer is a 422, `The Observation Profile could not be added.`

### `GET base/v1/users`

`data` is a list of users, each as `{ "properties": { "<column>": { "value": … } } }`. The columns are `id`, `user_id`, `role`, `organization_id`, `real_name`, `email_address`, `creation_date` and `last_update_date`. Passwords and passkeys are never sent.

### `POST base/v1/users`

| Parameter | |
|---|---|
| `user_id` | **Required.** Not in use by another user, and only of the characters a user name allows |
| `email_address` | **Required.** Not in use by another user |
| `role` | **Required.** A role named in the `capabilities` setting other than `everyone`, such as `admin`, `analyst` or `viewer`. Any other is refused with `A user's role is one of: <roles>.` |
| `real_name` | |

The new account has no password. OWA emails the user a link to set one. When the account cannot be created, the request is refused with `The user was not added. The error log says why.` `data` holds `user_id`, `email_address`, `real_name`, `role` and `invitation_sent`, which is `false` when the email could not be sent.

### `DELETE base/v1/users/<user_id>`

Deletes the user and their application passwords. A user cannot delete themselves.

### `POST base/v1/siteUsers`

| Parameter | |
|---|---|
| `siteId` | **Required.** An existing Profile's tracking id |
| `user_id` | **Required.** An existing user |

Access to one Profile of a Property is access to the Property. `data` holds `site` and `allowed_user`.

### `GET base/v1/reports`

A result set: metrics by dimensions over a date range, read from a Property's reporting cube. Every parameter is on [[Reporting API|v2-Reporting-API]].

The request must name its Property: `propertyId`, or `siteId` for a Profile's Property. Naming neither is refused with a 422, `Name the Property with propertyId, or a Profile with siteId.`, whoever asks. The REST API never reads or writes the last-Property cookie (`lpr`) the report screens use.

`api/base/v1/reports/<name>`, or a `report_name` parameter, is refused with a 422: `report_name is not supported. Ask for metrics and dimensions instead.`

### `GET base/v1/realtime`

| Parameter | |
|---|---|
| `propertyId` | **Required**, or `siteId` to name a Profile's Property. Naming neither is refused with the same 422 as `reports` |
| `visitorId` | One visitor's events in the window, instead of the summary |

Read from incoming events. It answers before a Property's first cube build. The summary holds `window` (`start`, `end`, `minutes`, 30, and `recentMinutes`, 5), `activeUsers` (`window`, the visitors in the window, and `recent`, those in its last `recentMinutes`), `perMinute`, `pages`, `events`, `goals`, `sources`, `countries`, `located`, `devices`, `recent` and `queued`, which is `true` when beacons are queued rather than written as they arrive. With `visitorId`, `data` is `{ "visitor": …, "events": [ … ] }`.

### `GET base/v1/notifications`

`data` is `{ "notifications": [ … ] }`, at most 1,000, each with `id`, `read`, `type`, `title`, `excerpt`, `url` and `published_at` (Unix time). Read notifications stay in the list until dismissed.

### `POST` and `DELETE base/v1/notifications/<notificationId>`

`POST` marks the notification read; `DELETE` dismisses it. Each acts on the signed-in user's copy only. `notificationId` is **required**, in the path or as a parameter.

### `GET base/v1/retentionPreview`

The confirmation the **Data retention** screens show before a save. Parameters are the proposed windows in months: `raw` (event data), `cube_default` (every Property's reports), or `cube` with `property_id` (one Property's), and `cube_inherit=1` for a Property going back to the install's window. An empty value means no window. `data` is `{ "preview": { "needed": …, "tone": …, "title": …, "paragraphs": [ … ], "proceed": … } }`. With `needed` false, the change needs no confirmation and the other keys are absent. See [[Data Retention|v2-Data-Retention]].

### `GET domstream/v1/domstreams`

| Parameter | |
|---|---|
| `siteId` | **Required.** The Profile the recording was made on |
| `recording_id` | **Required** |

`data` holds `recording_id`, `viewport_w`, `viewport_h` and `samples`, in recorded order. An unknown recording answers with no samples.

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
| 401 | No credential, a wrong one, a route that does not exist, a write with a read-only password, or a session-cookie request without a valid `nonce` | "Not authenticated." / "Check the API credentials or this user's permissions." |
| 401 | The request carries an API key or signature | "Not authenticated." / "API keys and request signatures are no longer accepted. Send an application password in the Authorization header instead." |
| 403 | A signed-in caller whose role lacks the route's capability, or access to the Property | "Error" / "Your account does not have access to this page.", with what was refused as its detail |
| 409 | `reports`: the Property has no reporting cube yet | Nothing; `data.notReady` says why |
| 422 | A required parameter is missing or invalid; `reports` or `realtime` naming neither `propertyId` nor `siteId`; a result set request that cannot be run; `POST sites` that made no Profile | The validation messages, "Name the Property with propertyId, or a Profile with siteId.", nothing with `data.request_errors`, or "The Observation Profile could not be added." |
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
