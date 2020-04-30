OWA provides a REST API for various functions. 

# Formulating a Request

## Endpoint

The OWA REST API endpoint is located at: `http://some.domain.com/path/to/owa/api/`

## Authentication

REST API requests are authenticated using OWA login cookies or via the OWA user's API key. The cookies or API key must be included with each request. API key may be passed using either the `x-api-key` http header or as the `owa_apiKey` parameter.

## Methods 

Here are the REST API routes and their parameters:
### Sites
#### GET /api/base/v1/sites (/api/?module=base&version=v1&do=sites)

Returns the list of tracked websites.

#### POST /api/base/v1/sites (/api/?module=base&version=v1&do=sites)

Adds a new tracked website to the sites Roster 

##### Request Params

|Param           | Description     |
|----------------|-----------------|
| `domain`       | **Required.** The fully qualified domain name (including the protocol). e.g. `http://some.domain.com` |
| `name`         | A label for the name of your website. |
| `description`  | A brief description of the site useful for notes. |
| `site_family`  | An arbitrary tag for grouping websites in the UI. |

#### DELETE /api/base/v1/sites (/api/?module=base&version=v1&do=sites)

##### Request Params

|Param           | Description     |
|----------------|-----------------|
| `siteId`       | **Required.** The id of the website to delete. |

### Users

#### GET /api/base/v1/users (/api/?module=base&version=v1&do=sites)

Returns a list of OWA users and their roles.
 
#### POST /api/base/v1/users (/api/?module=base&version=v1&do=sites)

##### Request Params

|Param           | Description     |
|----------------|-----------------|
| `user_id`      | **Required.** A unique user_id string. |
| `email_address`| A properly formed email address. |
| `real_name`    | The real name of the user |
| `role`         | **Required.** The role of the user. Possible values include `admin|analyst|viewer`. |

#### DELETE /api/base/v1/users/<user_id> (/api/?module=base&version=v1&do=sites&user_id=foo)

Deletes an OWA user.

|Param           | Description     |
|----------------|-----------------|
| `user_id`      | **Required.** A unique user_id string. |

### Site Users

#### POST /api/base/v1/siteUsers (/api/?module=base&version=v1&do=siteUsers)

##### Request Params

|Param           | Description     |
|----------------|-----------------|
| `user_id`      | **Required.** The user_id of an existing user. |
| `siteId`       | **Required.** The siteId of an existing tracked website. |

### Reports

#### GET /api/base/v1/reports (/api/?module=base&version=v1&do=reports)

Retrieves a custom report.

##### Request Params

See [[Data Access API]] for details on the request params for this route.

#### GET /api/base/v1/reports/latest_visits (/api/?module=base&version=v1&do=reports&report_name=latest_visits)

Returns a list of the latest visits.

##### Request Params

* `startDate` - a yyyymmdd data string (e.g. 20200415)
* `endDate` - a yyyymmdd data string (e.g. 20200415)
* `siteId` - a id of an existing tracked website

#### GET /api/base/v1/reports/visit/ (/api/?module=base&version=v1&do=reports&report_name=visit&sessionId=foo)

Returns the detail of a single visit.
##### Request Params

|Param           | Description     |
|----------------|-----------------|
|`sessionId`     | the ID of an existing session.|

#### GET /api/base/v1/reports/latest_actions (/api/?module=base&version=v1&do=reports&report_name=latest_actions)

Returns a list of the latest [[Actions|Action Tracking]].

##### Request Params

|Param           | Description     |
|----------------|-----------------|
| `startDate`    | a yyyymmdd data string (e.g. 20200415). |
| `endDate`      | a yyyymmdd data string (e.g. 20200415). |
| `siteId`       | The id of an existing tracked website. |

#### GET /api/base/v1/reports/clickstream (/api/?module=base&version=v1&do=reports&report_name=clickstream)

Returns the clickstream of a specific session. The clickstream is a time ordered list of the pages viewed within a given session.

##### Request Params

|Param           | Description     |
|----------------|-----------------|
|`sessionId`     | the ID of an existing session.|


#### GET /api/base/v1/reports/clicks (/api/?module=base&version=v1&do=reports&report_name=clicks)

Returns the click events for a given page URL or document id. 

##### Request Params

|Param           | Description     |
|----------------|-----------------|
| `pageUrl`      | A urlencoded url. |
| `document_id`  | The id of a document (webpage). |

# Working with the Response

The default format of any response is a JSON object that contains the following properties:

* `requestID` - a GUID for the request
* `error` - an array of any error or validation msgs
* `data` - the data payload. Will be empty on error
* `httpResponse` - info about the http request. currently just contains status_code

When working with a response object it's always best to first check if there are any errors populated in the `error` property. If there are no errors, then you can trust the value of `data`.
