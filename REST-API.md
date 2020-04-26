OWA provides a REST API for various functions. 

# Formulating a Request

## Authentication

REST API requests are authenticated using the OWA user's API key. The API key must be included with each request and may be passed using either the `x-api-key` http header or as the `owa_apiKey` parameter.

## REST Methods 

Here are the REST API routes and their parameters:
### Sites
#### GET /base/v1/sites (/?module=base&version=v1&do=sites)

Returns the list of tracked websites.

#### POST /base/v1/sites (/?module=base&version=v1&do=sites)

Adds a new tracked website to the sites Roster 

##### Request Params

* `domain` (required) - the fully qualified domain name (including the protocol). e.g. http://some.domain.com
* `name` - a label for the name of your website
* `description` - a brief description of the site useful for notes 
* `site_family` - an arbitrary tag for grouping websites in the UI.

#### DELETE /base/v1/sites (/?module=base&version=v1&do=sites)

##### Request Params

* `siteId` (required) - the id of the website to delete.

### Users

#### GET /base/v1/users (/?module=base&version=v1&do=sites)

Returns a list of OWA users and their roles.
 
#### POST /base/v1/users (/?module=base&version=v1&do=sites)

##### Request Params

* `user_id` (required) - a unique user_id string
* `email_address` - properly formed email address
* `real_name` - string
* `role` - a role string (admin, analyst, viewer, etc.)

#### DELETE /base/v1/users/<user_id> (/?module=base&version=v1&do=sites&user_id=foo)

Deletes an OWA user.

### Site Users

#### POST /base/v1/siteUsers (/?module=base&version=v1&do=siteUsers)

##### Request Params

* `user_id` (required) - a user_id of an existing user
* `siteId` (required) - a siteId of an existing tracked website

### Reports

#### GET /base/v1/reports (/?module=base&version=v1&do=reports)

Retrieves a custom report.

##### Request Params

See [[Data Access API]] for details on the request params for this route.

#### GET /base/v1/reports/latest_visits (/?module=base&version=v1&do=reports&report_name=latest_visits)

Returns a list of the latest visits.

##### Request Params

* `startDate` - a yyyymmdd data string (e.g. 20200415)
* `endDate` - a yyyymmdd data string (e.g. 20200415)
* `siteId` - a id of an existing tracked website

#### GET /base/v1/reports/visit/<sessionId> (/?module=base&version=v1&do=reports&report_name=visit&sessionId=foo)

Returns the detail of a single visit.

##### Request Params

* `sessionId` - the id of the session.

#### GET /base/v1/reports/latest_actions (/?module=base&version=v1&do=reports&report_name=latest_actions)

Returns a list of the latest [[Actions|Action Tracking]].

##### Request Params

* `startDate` - a yyyymmdd data string (e.g. 20200415)
* `endDate` - a yyyymmdd data string (e.g. 20200415)
* `siteId` - a id of an existing tracked website

#### GET /base/v1/reports/clickstream (/?module=base&version=v1&do=reports&report_name=clickstream)

Returns the clickstream of a specific session. The clickstream is a time ordered list of the pages viewed within a given session.

##### Request Params

* `sessionId` - the id of the session.

#### GET /base/v1/reports/clicks (/?module=base&version=v1&do=reports&report_name=clicks)

Returns the click events for a given page URL or document id. 

##### Request Params

* `pageUrl` - a urlencoded url
* `document_id` - an id of a document (page)

# Working with the Response

The default format of any response is a JSON object that contains the following properties:

* `requestID` - a GUID for the request
* `error` - an array of any error or validation msgs
* `data` - the data payload. Will be empty on error
* `httpResponse` - info about the http request. currently just contains status_code

When working with a response object it's always best to first check if there are any errors populated in the `error` property. If there are no errors, then you can trust the value of `data`.
