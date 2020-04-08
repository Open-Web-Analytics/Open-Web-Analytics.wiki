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

Here are the methods and their parameters:

### POST /api/siteProfile

Adds a new tracked website to the sites Roster 

#### Request Params

* `domain` (required)- the fully qualified domain name (including the protocol). e.g. http://some.domain.com
* `name` - a label for the name of your website
* `description` - a brief description of the site useful for notes 
* `site_family` - an arbitrary tag for grouping websites in the UI.