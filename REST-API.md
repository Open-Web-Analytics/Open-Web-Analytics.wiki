OWA provides a REST API for various functions. 

## Formulating a Request

## Working with the Response

The default format of any response is a JSON object that contains the following properties:

* `requestID` - a GUID for the request
* `error` - an array of any error or validation msgs
* `data` - the data payload. Will be empty on error
* `httpResponse` - info about the http request. currently just contains status_code

When working with a response object it's always best to first check if there are any errors populated in the `error` property. If there are no errors, then you can trust the value of `data`.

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

GET /base/v1/reports (/?module=base&version=v1&do=reports)


