> **This is the documentation for OWA 2.0, which has not been released yet.** 2.0 pages start at [[v2 Home|v2-Home]]. For the current release, see [[REST API|REST-API]].

OWA's REST API answers under `api/` in the install's directory. It lists and adds Observation Profiles, manages users and their access, and runs [[report queries|v2-Reporting-API]]. It is served by servers whose [[role|v2-Server-Roles]] is `full` or `api`.

The 2.0 API is version `v2`. Of `v1`, only [`base/v1/sites`](#v1) remains, for clients written against 1.x.

## Addressing a route

A route is a module, a version and a name, such as `base/v2/profiles`. Three URL forms reach it:

| Form | Example |
|---|---|
| Path | `https://owa.example.com/api/base/v2/profiles` |
| `rest_params` | `https://owa.example.com/api/index.php?rest_params=base/v2/profiles` |
| Separate parameters | `https://owa.example.com/api/index.php?module=base&version=v2&do=profiles` |

The path form needs the rewrite rule in OWA's own `.htaccess`, which turns `api/<path>` into `api/index.php?owa_rest_params=<path>`. On a server that does not read `.htaccess`, use one of the other two.

Two routes take an id in the path: `api/base/v2/users/<userId>` and `api/base/v2/profiles/<profileId>/users`. A segment past the route's own, such as `api/base/v2/profiles/x`, names no route and answers 401. A trailing slash names nothing.

## Authentication

A request signs in with an [[application password|v2-Application-Passwords]] in the `Authorization` header, as a Bearer token or HTTP Basic auth:

```bash
curl -H "Authorization: Bearer <password>" \
  "https://owa.example.com/api/base/v2/profiles"
```

An application password is the only credential the API takes. A signed-in session cookie is not read.

A password acts with its user's role and access to Properties, which each route checks.

API keys and request signatures (`apiKey`, `signature`, `X-API-KEY`, `X-SIGNATURE`) are refused with a **401** that says so, even beside a valid credential.

### Application passwords

Besides a Bearer token, as above, an application password can be sent as HTTP Basic auth with the user's user name, as `curl -u` sends it:

```bash
curl -u "<user name>:<password>" \
  "https://owa.example.com/api/base/v2/profiles"
```

With Basic auth, the user name must be the password's owner.

Only the `Authorization` header is read. A password sent in any other parameter or header is not recognised, and one sent as `apiKey` or `X-API-KEY` is refused as an API key.

#### When a request is refused

A request is refused with a **401** when:

- it carries no application password
- application passwords are turned off (`app_passwords_enabled`)
- the request did not arrive over HTTPS and `app_passwords_require_https` is on
- the password is wrong or has been revoked
- Basic auth names a user other than the password's owner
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

That needs [[Apache|v2-Technical-Requirements#web-server]] to read `.htaccess`, with `AllowOverride AuthConfig FileInfo` or `All`. An install that does not use `.htaccess` (`AllowOverride None`) needs that line, or this one, in the server or virtual host configuration:

```apache
# Apache 2.4.13 or later
CGIPassAuth On
```

OWA reads the header from `HTTP_AUTHORIZATION`, `REDIRECT_HTTP_AUTHORIZATION`, or, for Basic auth a server has already parsed, `PHP_AUTH_USER` and `PHP_AUTH_PW`. nginx passes it to PHP-FPM without any setting.

## Requests

- `GET` and `HEAD` read the query string. A `HEAD` request is answered by the route's `GET`.
- `POST` and `DELETE` send their parameters as a JSON object in the body, with `Content-Type: application/json`. Any other content type is refused with a **415**, a `DELETE` with no parameters included. A body that is not JSON, or not a JSON object, is refused with a **400**; one longer than 1,048,576 bytes with a **413**.
- An id in the path fills its parameter.
- Parameter names carry no prefix: `propertyId`, not `owa_propertyId`.
- Each route takes the parameters in its table under [Routes](#routes). A parameter the route does not take, or a value the parameter does not take, such as a missing required one or a user that does not exist, is refused with a **400** before the route acts. `error` names each refused parameter and what it takes.
- Parameter values are stripped of HTML tags on arrival: a `<` followed by a letter, `/`, `!` or `?`, to the next `>`, and comments. Any other `<`, as in `"operator": "<"`, is kept.

```bash
curl -X POST -H "Authorization: Bearer <password>" \
  -H "Content-Type: application/json" \
  -d '{"userId": "jordan", "emailAddress": "jordan@example.com", "role": "analyst"}' \
  "https://owa.example.com/api/base/v2/users"
```

## Routes

Modules register routes with `registerRestApiRoute()` in their `registerApiMethods()`. OWA ships these:

| Method | Route | Capability | Success | Does |
|---|---|---|---|---|
| `GET` | `base/v2/profiles` | `view_site_list` | 200 | Lists the Observation Profiles the user may see |
| `POST` | `base/v2/profiles` | `edit_sites`; `create_properties` when it makes a Property | 201 | Adds an Observation Profile |
| `POST` | `base/v2/profiles/<profileId>/users` | `edit_sites` | 201, or 200 when the user had access | Gives a user access to a Profile's Property |
| `GET` | `base/v2/users` | `edit_users` | 200 | Lists users |
| `POST` | `base/v2/users` | `edit_users` | 201 | Adds a user and emails them an invitation |
| `DELETE` | `base/v2/users/<userId>` | `edit_users` | 200 | Deletes a user |
| `POST` | `base/v2/reports` | `view_reports` | 200 | Runs a [[report query\|v2-Reporting-API]] |
| `GET`, `POST` | `base/v1/sites` | As `base/v2/profiles` | 200, 201 | [The 1.x route](#v1) |

An `OPTIONS` request to any route is a CORS preflight, answered without authentication.

### `GET base/v2/profiles`

The Observation Profiles the user may see: every live one for an administrator, else those of the Properties the user has been given. Archived Profiles are not listed.

`data` is a list of Profiles, each:

| Field | |
|---|---|
| `profileId` | The Profile's tracking id |
| `name` | Its name |
| `propertyId`, `propertyName` | Its [[Property\|v2-Organizations-Properties-and-Profiles]]. `propertyName` is empty when it has none |
| `streamType` | `web` or `app` |
| `domain` | A web Profile's domain |
| `appId` | An app Profile's bundle ID or package name |
| `description` | Its description |

### `POST base/v2/profiles`

<!-- BEGIN GENERATED: rest-post-base-v2-profiles -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `domain` | `<url>` |  | Required for a web Profile. Its domain: an http:// or https:// prefix and trailing slashes are dropped, and a port or a path is kept. |
| `propertyId` | An existing Property's id. |  | The Property to add the Profile to. Without it, the live Property with the same domain, else a new one. |
| `propertyName` | Text. |  | Required when a new Property is made: its name. |
| `streamType` | One of `web`, `app`. | `web` | What the Profile observes. |
| `appId` | `<id>` |  | Required for an app Profile: its bundle ID or package name. |
| `description` | Text. |  | Stored on the Profile. |

<!-- END GENERATED: rest-post-base-v2-profiles -->

The Profile is named "Observation Profile" and a number. `data` is the new Profile, as `GET` lists it. A new web Profile's tracking bundle is published at once. When no Profile was made, the answer is a 422, `The Observation Profile could not be added.` A `propertyId` naming an archived Property is refused with a 422, `That Property is archived. Restore it first, or add the Profile to another Property.`

### `POST base/v2/profiles/<profileId>/users`

<!-- BEGIN GENERATED: rest-post-base-v2-profiles-users -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `profileId` | An existing live Profile's site id. | Required | The Profile. A grant on one Profile of a Property is a grant on the Property. Also the path segment: `base/v2/profiles/<profileId>/users`. |
| `userId` | An existing user's user id. | Required | The user given access. |

<!-- END GENERATED: rest-post-base-v2-profiles-users -->

Access to one Profile of a Property is access to the Property. The caller needs `edit_sites` and access to that Property; a `profileId` that names no Profile answers 403.

`data` holds `profileId`, `propertyId`, `user`, the user as `GET base/v2/users` lists them, and `granted`. The answer is 201 with `granted` `true` when the access is given, and 200 with `granted` `false` when the user had it already. An archived Profile is refused: `Profile <profileId> is archived.`

### `GET base/v2/users`

`data` is a list of users, by user name, each:

| Field | |
|---|---|
| `userId` | The user name |
| `realName` | The user's name |
| `emailAddress` | Their email address |
| `role` | Their role |
| `created` | When the account was made, Unix time |

Passwords and passkeys are never sent.

### `POST base/v2/users`

<!-- BEGIN GENERATED: rest-post-base-v2-users -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `userId` | `<user name>` | Required | The user name the new user signs in with. Not in use by another user. |
| `emailAddress` | An email address. | Required | Where the invitation is sent. Not in use by another user. |
| `role` | One of `admin`, `analyst`, `viewer`. | Required | A role named in the capabilities setting, other than everyone. |
| `realName` | Text. |  | The user's name. |

<!-- END GENERATED: rest-post-base-v2-users -->

A `userId` or `emailAddress` another user has is refused with a 422. The new account has no password. OWA emails the user a link to set one. When the account cannot be created, the answer is a 422, `The user was not added. The error log says why.` `data` is the user, as `GET` lists them, with `invitationSent`, which is `false` when the email could not be sent.

### `DELETE base/v2/users/<userId>`

<!-- BEGIN GENERATED: rest-delete-base-v2-users -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `userId` | `<user name>` | Required | The user to delete. Also the path segment: `base/v2/users/<userId>`. |

<!-- END GENERATED: rest-delete-base-v2-users -->

Deletes the user, their access to Properties, their application passwords, notifications and favourites. The reports they shared pass to the user deleting them; their other reports are deleted.

| Answer | When |
|---|---|
| 200 | The user was deleted. `data` is `{ "userId": … }` |
| 404 | No user has that user name |
| 422 | The user is the caller, `You cannot delete your own account.`, or the only admin account, `The only admin account cannot be deleted. Give another user the admin role first.` |
| 500 | The database did not delete the user: `The user was not deleted. The error log says why.` |

### `POST base/v2/reports`

A report query: metrics by dimensions over a date range, read from a Property's reporting cube. The parameters, the filters and the answer are on [[Reporting API|v2-Reporting-API]].

<!-- BEGIN GENERATED: rest-post-base-v2-reports -->

| Parameter | Value | Default | Description |
|---|---|---|---|
| `propertyId` | An existing Property's id. |  | The Property the report is of. Required unless siteId is given. |
| `siteId` | An existing Profile's site id. |  | One of the Property's Profiles, to report on it alone. Names the Property when propertyId is not given. |
| `metrics` | A JSON list: `["<metric>", ...]` | Required | The metrics. |
| `dimensions` | A JSON list: `["<dimension>", ...]` |  | The dimensions to break the metrics down by. |
| `sort` | A JSON list: `[{"name": <name>, "descending": <true\|false>}, ...]` |  | The sort order, by metrics and dimensions of the query; descending is false when left out. |
| `segment` | A JSON list: `[{"dimension": <name>, "operator": <operator>, "value": <value>}, ...]` |  | A segment: the sessions or visitors to count, as dimension filters. |
| `dimensionFilters` | A JSON list: `[{"dimension": <name>, "operator": <operator>, "value": <value>}, ...]` |  | Conditions on dimensions, all of which a row meets. operator is == when left out; empty and notEmpty take no value. |
| `metricFilters` | A JSON list: `[{"metric": <name>, "operator": <operator>, "value": <number>}, ...]` |  | Conditions on the metrics' values for each row, all of which a row meets. operator is == when left out. |
| `period` | One of `today`, `yesterday`, `this_week`, `last_seven_days`, `last_week`, `last_28_days`, `last_thirty_days`, `this_month`, `last_month`, `last_90_days`, `quarter_to_date`, `this_year`, `last_year`, `date_range`. |  | The reporting period: today when neither it nor dates are given; date_range with startDate and endDate. |
| `startDate` | A date, yyyymmdd. |  | The first day, with endDate. |
| `endDate` | A date, yyyymmdd. Not before `startDate=`. |  | The last day, with startDate. |
| `startTime` | A whole number of at least 0. |  | The start of a time range in Unix time, with endTime, in place of dates. |
| `endTime` | A whole number of at least 0. |  | The end of a time range in Unix time, with startTime. |
| `page` | A whole number of at least 1. |  | The page of rows. |
| `resultsPerPage` | A whole number from 1 to 1000. |  | Rows per page. |
| `compare` | One of `previous_period`, `previous_period_dow`, `previous_year`, `previous_year_dow`, `date_range`. |  | A period to compare with; date_range with compareStartDate and compareEndDate. |
| `compareStartDate` | A date, yyyymmdd. |  | The comparison's first day, with compare=date_range. |
| `compareEndDate` | A date, yyyymmdd. Not before `compareStartDate=`. |  | The comparison's last day, with compare=date_range. |
| `rowValues` | A JSON object: `{<dimension>: [<value>, ...], ...}` |  | Only the rows with these values of the query's dimensions, at most 25 values a dimension. |

<!-- END GENERATED: rest-post-base-v2-reports -->

`data` is a result set, with these fields and no others:

<!-- BEGIN GENERATED: result-set-fields -->

| Field | Type | |
|---|---|---|
| `page` | integer | This page, from 1: rows (page - 1) * resultsPerPage + 1 to page * resultsPerPage. |
| `resultsPerPage` | integer or null | Rows a page. null when the result set is not paged. |
| `more` | boolean or null | true when a row exists past this page. |
| `totalRows` | integer or null | The rows of the result, counted up to ten pages past this one. null when the result set is not paged. |
| `totalCapped` | boolean | true when the count stopped ten pages past this one, and totalRows is a lower bound. |
| `aggregates` | object | The totals over every row: metric name => cell. |
| `resultsRows` | list | The rows of this page, each name => cell. Empty without dimensions. |
| `query` | object or null | The request as it was taken, the defaults filled: its parameters, with page and resultsPerPage. Post it again with another page for that page. |
| `timePeriod` | object or null | period, startDate, endDate, startTime, endTime, label, currentHour, axisEndDate. |
| `labels` | object or null | Name => label for each metric and dimension of the query, rows or none. |
| `compare` | object or null | The comparison, when compare was asked for: compare, startDate, endDate and its aggregates. |
| `asOf` | integer or null | When the cube rows read were built, Unix time. null with no rows. |
| `currencyExponent` | integer | How many digits of a currency value are below the major unit, for the Property's currency. |
| `relatedDimensions` | object | The dimensions that could be added to this query, by group. |
| `relatedMetrics` | object | The metrics that could be added to this query, by group. |
| `notReady` | object or null | Why the Property has no cube yet. null otherwise. |
| `unavailable` | string or null | Why the database could not answer. null otherwise. |
| `errors` | list or null | Messages about the query, the request errors among them. |
| `request_errors` | list | The messages that refused the query: it was not run. |
| `guid` | string or null | A hash of the result set, which changes when its content does. |

<!-- END GENERATED: result-set-fields -->

## Responses

Every response is JSON, sent with `Content-Type: application/json; charset=utf-8` and `Cache-Control: private, no-store`:

```json
{
    "data": { … },
    "error": null
}
```

| Field | |
|---|---|
| `data` | The route's answer; `null` when it has none |
| `error` | Why the request was refused, as one message; `null` on success |

## Status codes

| Status | When |
|---|---|
| 200, 201 | Success, as listed under [Routes](#routes). A `GET` answers 200 |
| 400 | A parameter the route does not take, or a value the parameter does not take; a body that is not a JSON object |
| 401 | No application password, a wrong one, a route that does not exist, or an API key or signature |
| 403 | A caller whose role lacks the route's capability, or who has no access to the Property |
| 404 | `DELETE users/<userId>` of no user |
| 405 | A method the route does not take. `Allow` lists the ones it does |
| 409 | `reports`: the Property has no reporting cube yet |
| 413 | A body longer than 1,048,576 bytes |
| 415 | A `POST` or `DELETE` whose `Content-Type` is not `application/json` |
| 422 | A value the route's rules refuse, such as a user name in use, half a date range, an archived Property, or deleting yourself; a report query that cannot be run; `POST profiles` that made no Profile |
| 500 | `DELETE users/<userId>`: the database did not delete the user |
| 503 | A schema update is pending, `Cannot perform action. OWA Updates required.`; or `reports`: the database refused a statement, or stopped one at the time limit |

An unknown route answers exactly as a failed sign-in does. To clear the 503 for a pending schema update, [[run the update|v2-Updating]].

## v1

`GET` and `POST base/v1/sites` are kept as 1.x shipped them, for the PHP SDK and the WordPress plugin. A new client should use `base/v2/profiles`.

- Parameters are read from the query string and a form-encoded body (`application/x-www-form-urlencoded` or `multipart/form-data`), with or without the `owa_` prefix. When a request carries both spellings, the prefixed one is used. A JSON body is refused with a **415**.
- Authentication is as for v2: an application password only.
- The answer is the 1.x envelope:

```json
{
    "requestId": "4611686018427387904",
    "httpResponse": { "status_code": 200 },
    "error": [],
    "data": { … }
}
```

`requestId` is a random number identifying the request, as a string. `error` is a list: a refusal adds `{ "headline": …, "msg": … }`; failed validation adds an object of parameter name => message.

`GET base/v1/sites` answers with an object keyed by each Profile's `site_id`. Each entry holds the Profile's columns (`site_id`, `name`, `domain`, `description`, `property_id`, `site_family` and the rest) and `property_name`, empty when the Profile has no Property.

`POST base/v1/sites` takes:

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

`data` is the new Profile's row; `false` with a 422 when none was made.

## CORS

A browser request from another origin is allowed only from the domain of a live web Observation Profile, or a subdomain of it, over `http` or `https`. `www.example.com` and `example.com` count as one domain. The port is not compared. The answer then carries `Access-Control-Allow-Origin` with the request's origin. No answer carries `Access-Control-Allow-Credentials`. Every answer carries `Vary: Origin`.

A preflight allows the methods `GET, POST, DELETE, OPTIONS` and the headers `Authorization, X-API-KEY, X-SIGNATURE, Content-Type`, for 600 seconds. A request sending either key header gets the 401 that names their replacement.

## Changes from 1.x

| 1.x | 2.0 |
|---|---|
| API key in `owa_apiKey` or `X-API-KEY`, with a signature | Refused. Use an [[application password\|v2-Application-Passwords]] |
| A signed-in session cookie | Not read. Use an application password |
| Form-encoded parameters, `owa_` prefixed | `v2`: a JSON body, names without a prefix |
| `{ requestId, httpResponse, error, data }` | `v2`: `{ data, error }`, with the status as the HTTP status |
| `base/v1/sites` | `base/v2/profiles`. `base/v1/sites` remains |
| `base/v1/users`, `base/v1/siteUsers` | `base/v2/users`, `base/v2/profiles/<profileId>/users` |
| `GET base/v1/reports` | `POST base/v2/reports`, with [[filters as JSON\|v2-Reporting-API#filters]] |
| Named reports under `reports/<report_name>` (`latest_visits`, `visit`, `latest_actions`, `clickstream`, `transactions`, `transaction`, `transaction_items`) | Removed. Query the dimensions you need |
| JSONP | Not offered. Responses are JSON |
| `segment=id::<n>` | Refused. A segment is [[a list of dimension filters\|v2-Reporting-API#segments]] |
