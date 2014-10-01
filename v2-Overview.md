This overview introduces you to the Cedexis API.

The Cedexis API allows you to access your Cedexis data programmatically.  You can use the Cedexis API to add or edit new Openmix applications, query Radar and Page Load Time measurement data, and more.

This documentation covers Version 2 of the API, which was released in 2013.  

# API URL
The API is available at:

### `https://api.cedexis.com/api/v2/...`

<a name="livedocs"></a>
# Live Docs
The Live Docs are an interactive way to learn about and use the Cedexis API.  The Live Docs run in a browser window and are accessible by logging into the Cedexis Portal.  The Live Docs list all available endpoints, grouped by functional area, including full documentation for every endpoint (allowable parameter values, tips, etc.).  

### Important Note about the Live Docs
<font color="red">The Live Docs operate against your **production data**.</font>  We don't provide a dev environment to test your API client code.  This means you must **be careful** when using the Live Docs because you will be operating on **live production data**.

<a name="accesslivedocs"></a>
### Accessing the Live Docs
1. Log into the [Cedexis Portal](https://portal.cedexis.com/)
1. Navigate to *Admin -> [Cedexis API (beta)](https://portal.cedexis.com/apiresources.html)*

You'll see links to the Live Docs grouped by functional area.  Click on one of the areas to start exploring the Live Docs.


<a name="explore"></a>
### Exploring the API
[[livedocs.png]]

When you open the Live Docs for a functional area, you'll see a list titled **API Endpoints**.  These are the endpoints available in the functional area you selected.  

Clicking on a specific endpoint will show you:

* The relative and absolute endpoint URI
* Any required parameters along with descriptions
* The response structure

Even better, you'll be able to invoke the endpoint directly from the Live Docs just by clicking.  **Careful, remember that this is production data**.  

The Live Docs are a very valuable resource when programming against the Cedexis API as they contain the most complete endpoint documentation available.  

**Please remember that you are interacting with production data.**

<a name="versions"></a>
# API Versions
All API requests include a version in the URL.  Here's an example:

* `https://api.cedexis.com/api/v2/reporting/platforms.json`

The `v2` in the URL indicates that version 2 of the API should be used.  This is currently the only valid version and must always be included in all API requests.

<a name="formats"></a>
# Data Formats
### Timestamps
All timestamps are formatted using the following [ISO 8601](http://www.w3.org/TR/NOTE-datetime) format:

**Complete date plus hours, minutes and seconds:**

`YYYY-MM-DDThh:mm:ssTZD`

All of the following examples are equivalent:
* `1997-07-16T19:20:30+01:00`
* `1997-07-16T18:20:30+00:00`
* `1997-07-16T18:20:30Z`

Additionally, all timestamps output from the API are always relative to UTC (+00:00).  

<a name="options"></a>
# Options
### Strict Mode
By default, the API will silently ignore any properties passed in that are unrecognized.  To cause the API to fail fast if you pass in an invalid property (helpful during development and debugging), pass `meta.strict=true` in the query string.  Example:

`/v2/config/referers.json?meta.strict=true`

### Pretty Print Mode
By default, the API returns unformatted JSON.  To cause the API to return pretty printed JSON (helpful during development and debugging), pass `meta.pretty=true` in the query string.  Example:

`/v2/config/referers.json?meta.pretty=true`

<a name="verbs"></a>
# HTTP Verbs
Different HTTP verbs (`GET`, `POST`, etc.) are used for different interactions with the API.  Most of the time the required verbs for a particular operation will be included in documentation, but it's helpful to have a general understanding of how the verbs are used.

* `POST` - create new resources (Openmix applications, users, etc.)
* `GET` - read resources (platforms, Radar performance data, etc.)
* `PUT` - update existing resources (referers, Openmix applications, etc.)
* `DELETE` - delete resources (users, platforms, etc.)

<a name="statuscodes"></a>
# HTTP Status Codes
[HTTP status codes](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) are an important piece of metadata offered by the API and can be used to determine the outcome of an API request.  By inspecting the status code, which is included as an HTTP header, you can determine if there was a problem with the request, and what the type of problem was (authorization, resource not found, etc.).

All API responses are classified using one of the following response types:

### Successful 2xx
This class of response codes indicates success.

1. `200` - `OK` - success, and a resource is included in the response; typically returned by `GET` requests
1. `201` - `Created` - success, and the created resource is included in the response; typically returned by `POST` requests
1. `204` - `No Content` - success, however no other content is contained in the response; typically returned by `PUT` and `DELETE` requests

### Client Error 4xx
This class of response codes indicates that your client has made a mistake, for example, a 404 code indicates that the specified resource wasn't found.  These types of errors are typically recoverable (e.g. try the request again with the correct URL).

1. `400` - `Bad Request` - general error status code indicating that your client did something wrong
1. `401` - `Unauthorized` - the request requires user authentication; try the request again, making sure your OAuth parameters are set correctly
1. `403` - `Forbidden` - the client does not have the privileges required to access the resource
1. `404` - `Not Found` - the requested resource was not found

### Server Error 5xx
This class of response codes indicates that an internal server issue occurred (e.g. the server was not able to connect to a back end database).  

1. `500` - `Internal Server Error` - an internal server error occurred
1. `503` - `Service Unavailable` - the server is overloaded and can't process the request

<a name="errors"></a>
# Error Responses
When an error occurs, the API will attempt to provide you with as much detail as possible regarding what went wrong.

Here's what a typical API error response looks like:

```json
{
  "httpStatus": 500,
  "errorDetails": [
    {
      "developerMessage": "the parameter 'foo' is required",
      "userMessage": "Please enter a value for 'foo'",
      "errorCode": "APIERR_702535",
      "field": "foo",
      "moreInfo": "http://kb.cedexis.com/.…"
    }
  ]
}
```

The error response contains an `httpStatus` code that matches the HTTP status code from the HTTP header - it's just included in the response for convenience.  

The error response will also contain zero or more detailed error descriptions in the `errorDetails` array (the above example includes only one entry) - one for each error detected.  Each entry in `errorDetails` contains the following fields:

* `developerMessage` - A plain English message that a developer can use to debug the problem
* `userMessage` - A message that can be shown to the end user
* `field` - The field that the error relates to
* `errorCode` - An internal system error code that you should include if talking with Cedexis support about the error
* `moreInfo` - A link to a page with more information regarding the error, or any other helpful information

None of the error detail fields mentioned above are guaranteed to have values set, so your application should account for this accordingly.

<a name="ratelimiting"></a>
# Rate Limiting
In an effort to keep the API usable and performant for all users, rate limiting is applied to ensure that no single user can overwhelm the system.  In practice, this means you can only request some resources a certain number of times before the server responds with a `503` error.

### What Is Rate Limited?
Rate limiting is only applied to certain endpoints.  Currently, some of the reporting endpoints (Radar, page load time, Openmix, and Sonar reporting queries) and the Openmix create/update application endpoint are rate limited.

Rate limiting applies to the following endpoints:

* `GET /v2/reporting/radar.json`
* `GET /v2/reporting/pageload.json`
* `GET /v2/reporting/openmix.json`
* `GET /v2/reporting/sonar.json`
* `PUT|POST /v2/config/applications/dns.json`

These endpoints represent particularly server intensive operations, so they're rate limited.  

### Exceeding the Rate Limit
If you exceed the rate limit during a particular period, any request to rate limited resources will return an error response (see [Error Responses](#errors), above) until the interval roles over.  The status code will be `503` (`Service Unavailable`).

Example:

```json
{
  "httpStatus": 503,
  "errorDetails": [
    {
      "developerMessage": "Rate limit exceeded. 227 requests in last 15 minutes. Try again later.",
      "userMessage": null,
      "errorCode": "APIERR_F91345",
      "field": null,
      "moreInfo": "https://github.com/cedexis/webservices/wiki/v2-Overview#rate-limiting"
    }
  ]
}
```
