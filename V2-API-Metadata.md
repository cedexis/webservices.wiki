The Cedexis API provides metadata in addition to the dimension and fact data.  

The metadata available can be split into three groups:

* [HTTP Verbs](#verbs)
* [HTTP Status Codes](#statuscodes)
* [Error Responses](#errors)

<a name="verbs"></a>
# HTTP Verbs
Different HTTP verbs (`GET`, `POST`, etc.) enable different interactions with the API.  

*Note: currently the only HTTP verb supported by the API is `GET`.*

* ~~`POST` - create~~ (not yet supported)
* `GET` - read
* ~~`PUT` - update~~ (not yet supported)
* ~~`DELETE` - delete~~ (not yet supported)

<a name="statuscodes"></a>
# HTTP Status Codes
[HTTP status codes](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) are an important piece of metadata offered by the API and can be used to determine the outcome of an API request.  By inspecting the status code, which is included as an HTTP header, you can programmatically determine if there was a problem with the request, and what type of problem occurred (authorization, resource not found, etc.).

All API responses are classified using one of the following response types:

1. `200` - `OK` - success, no errors were encountered
1. `400` - `Bad Request` - general error status code indicating that your client did something wrong
1. `401` - `Unauthorized` - your client is not authorized to access the resource
1. `404` - `Not Found` - the requested resource was not found
1. `500` - `Internal Server Error` - an internal API error occurred (like a bug in the API code itself)

<a name="errors"></a>
# Error Responses
When an error does occur, the API will attempt to provide you with as much detail as possible regarding what went wrong.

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

The error response will also contain zero or more detailed entries in the `errorDetails` array (the above example includes only one entry) - one for each error detected.  Each entry in `errorDetails` contains the following fields:

* `developerMessage` - A plain English message that a developer can use to debug the problem
* `userMessage` - (optional) A message that can be shown to the end user
* `field` - (optional) The field that the error relates to
* `errorCode` - An internal system error code that you should include if talking with Cedexis support about the error
* `moreInfo` - (optional) A link to a page with more information regarding the error, or any other helpful information

None of the error detail fields mentioned above are guaranteed to have values set, so your application should account for this accordingly.

<a name="nextsteps"></a>
# Next Steps
Now that you have an overview of the Cedexis API, you'll probably want to start writing some code to use it.  See the [[Next Steps|v2 Next Steps]] to learn where to go from here.