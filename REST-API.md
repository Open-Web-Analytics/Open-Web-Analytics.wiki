OWA provides a REST API for various functions. 

# Formulating a Request

## Endpoint

The OWA REST API endpoint is located at: `http://some.domain.com/path/to/owa/api/`

## Authentication

### Version 1.7.2 or earlier

REST API requests are authenticated using OWA login cookies or via the OWA user's API key. The cookies or API key must be included with each request. API key may be passed using either the `X-API-KEY` http header or as the `owa_apiKey` query string parameter.

### Version 1.7.3 or later 

REST API requests are authenticated using OWA login cookies or via a properly signed API request. 

#### Creating a Signed API request

The steps to create a properly signed API request are as follows:

1. Create a canonical request url.
1. Use the canonical request url and additional metadata to create a string for signing.
1. Use your secret OWA_AUTH_KEY (in your owa-config.php file) and the string from the previous step, to create a signature.
1. Add the resulting signature and your API key to the HTTP request as either http headers or as query string parameters.

The resulting signed API request URL would look as follows:

```
GET http://my.domain.com/api?
   &owa_version=v1
   &owa_module=base
   &owa_do=users
   &owa_apiKey=__YOUR_API_KEY__
   &owa_signature=__COMPUTED_STRING__
```

##### Step 1: Generate the canonical URL

The canonical request URL is the protocol + endpoint + URI + any query string required. For example:

``` http://my.domain.com/api/base/v1/users ```

or 

``` http://my.domain.com/api/?owa_module=base&owa_version=v1&owa_do=users ```

**NOTES:** the canonical URL should NOT include your API Key. Also, all query string values should be url encoded.

##### Step 2: Generate the signing string

Create a string that will be used to compute the signature. The string should be a concatenation of the following values in this exact order:

1. the text: OWASIGNATURE
2. your apiKey
3. the canonical request url
4. the date in "Ymd" format (e.g. 20210630). Must be UTC time.
5. your secret OWA_AUTH_KEY

Using PHP this would would be constructed as follows;

```php
$signing_string = "OWASIGNATURE" . $apiKey . $requestUrl .  date( 'Ymd' ) . $owa_auth_key; 
```

##### Step 3: Create the signature value

Once the signing string is created, use it to make a hash-based message authentication code (HMAC) by using the SHA256 algorithm. The resulting signature value must then be base-64 encoded.

##### Step 4

Add the signature  and your API key to the request url by using either 1) the ```owa_apiKey``` and ```owa_signature``` query string parameters OR 2) the ```X-API-KEY``` and ```X-SIGNATURE``` HTTP headers of the request.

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
