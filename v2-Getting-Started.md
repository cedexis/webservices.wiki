This getting started guide introduces you to the Cedexis API and walks through the steps required to access it.

The Cedexis API allows you to access your Cedexis data programmatically.  You can use the Cedexis API to add or edit new Openmix applications, query Radar and Page Load Time measurement data, and more.   

This documentation covers Version 2 of the API, which was released in 2013.  

<a name="signup"></a>
# Sign Up
If you haven't done so already, you'll need to sign up for a [Cedexis account](https://portal.cedexis.com/public/signup.html) to get access to the API.  

# API URL
The API is available at:

### `https://portal.cedexis.com/api/v2/...`

# Areas of the API
The API is divided into the following functional areas:

* **Configuration** (`/v2/config/...`) - Radar, Openmix, Sonar, Fusion, and Alerts configuration is performed through this area.
* **Reporting** (`/v2/reporting/...`) - Used for querying reporting data for both ad hoc and on demand reports.
* **Actions** (`/v2/actions/...`) - Actions such as Fusion Purge are invoked through this API. The status of each action is also available through this API.
* **Meta** (`/v2/meta/...`) - UI and system-specific meta information such as L10N strings.

Notice that each area has a base URL associated with it.  For example, if you want to access reporting functionality, you'll know to look somewhere under `/v2/reporting/...`

The [Live Docs](#livedocs) are split out by functional area as well, which makes it easier to find the methods you're interested in.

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

When you open the Live Docs for a functional area, you'll see a list titled **API Endpoints**.  These are the endpoints available in the functional area you selected.  You'll be able to see full documentation when you click on any endpoint.  Even better, you'll be able to invoke the endpoint directly from the Live Docs.  

Clicking on a specific endpoint will show you:

* The relative and absolute endpoint URI
* Any required parameters along with descriptions
* The response structure

Even better, you'll be able to invoke the endpoint directly from the Live Docs just by clicking (**careful, remember that this is production data**).  

The Live Docs are a very valuable resource when programming against the Cedexis API as they contain the most complete endpoint documentation available.  

**Please remember that you are interacting with production data.**

# Conventions
The Cedexis API relies on a few conventions to make using it easier.  Understanding these conventions will help you use the API more efficiently.    

* [API Versions](#versions)
* [HTTP Verbs](#verbs)
* [HTTP Status Codes](#statuscodes)
* [Error Responses](#errors)

<a name="versions"></a>
## API Versions
All API requests include a version in the URL.  Here's an example:

* `https://portal.cedexis.com/api/v2/reporting/platforms.json`

The `v2` in the URL indicates that version 2 of the API should be used.  This is currently the only valid version and must always be included in all API requests.

<a name="verbs"></a>
## HTTP Verbs
Different HTTP verbs (`GET`, `POST`, etc.) are used for different interactions with the API.  Most of the time the required verbs for a particular operation will be included in documentation, but it's helpful to have a general understanding of how the verbs are used.

* `POST` - create new resources (Openmix applications, users, etc.)
* `GET` - read resources (platforms, Radar performance data, etc.)
* `PUT` - update existing resources (referers, Openmix applications, etc.)
* `DELETE` - delete resources (users, platforms, etc.)

<a name="statuscodes"></a>
## HTTP Status Codes
[HTTP status codes](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) are an important piece of metadata offered by the API and can be used to determine the outcome of an API request.  By inspecting the status code, which is included as an HTTP header, you can determine if there was a problem with the request, and what the type of problem was (authorization, resource not found, etc.).

All API responses are classified using one of the following response types:

### Successful 2xx
This class of response codes indicates success.

1. `200` - `OK` - success, no errors were encountered
1. `201` - `Created` - success, 

### Client Error 4xx
This class of response codes indicates that your client has made a mistake, for example, a 404 code indicates that the specified resource wasn't found.  These types of errors are typically recoverable (e.g. try the request again with the correct URL).

1. `400` - `Bad Request` - general error status code indicating that your client did something wrong
1. `401` - `Unauthorized` - your client is not authorized to access the resource
1. `404` - `Not Found` - the requested resource was not found

### Server Error 5xx
This class of response codes indicates that an internal server issue occurred (e.g. the server was not able to connect to a back end database).  

1. `500` - `Internal Server Error` - an internal server error occurred 
1. `503` - `Service Unavailable` - the server is overloaded and can't process the request

<a name="errors"></a>
## Error Responses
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
In an effort to keep the API usable and performant for all users, a rate limiting algorithm is applied to ensure that no single user can overwhelm the system.  In practice, this means you can only request some resources a certain number of times before the server responds with an error.

### What Is Rate Limited?
Rate limiting is only applied to a subset of the reporting endpoints (Radar, page load time, and Openmix reporting queries).  There is no rate limiting applied to the rest of the API.  For example, issuing an API request to create an Openmix application is not rate limited.   

Rate limiting applies to the following endpoints:

* `/v2/reporting/radar.json`
* `/v2/reporting/pageload.json`
* `/v2/reporting/openmix.json`

These three endpoints represent particularly server intensive operations, so they're rate limited.  

### Exceeding the Rate Limit
If you exceed the rate limit for a particular period (currently a 15 minute interval), any request to rate limited resources will return an error response (see [Error Responses](#errors), above) until the interval roles over.  The status code will be `503` (`Service Unavailable`).

Example:

```json
{
  "httpStatus": 503,
  "errorDetails": [
    {
      "developerMessage": "Rate limit exceeded. 151 requests in last 15 minutes. Try again later.",
      "userMessage": "Please enter a value for 'foo'",
      "errorCode": "APIERR_F91345",
      "field": null,
      "moreInfo": "http://kb.cedexis.com/.…"
    }
  ]
}
```