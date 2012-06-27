The Cedexis API is a REST API which uses the four HTTP request methods to perform actions on objects.  The four request methods are:

* GET - load an object
* POST - create an object
* PUT - update an object
* DELETE - delete an object

**Note:** some HTTP clients do not actually support the PUT and DELETE methods so they can be simulated by including a `_method` parameter in the request either in query string for GET or request body for POST with a value of either `PUT` or `DELETE`.

# Configuration Objects

The objects which can be manipulated via the Cedexis web service include [[Provider|Provider Calls]], [[Application|Application Calls]], and [[User|User Calls]].  Each of these is associated with a specific [[Customer|Account Management Calls]] via a one-to-many relationship between `Customer` and the object.  It is possible to fetch a list of each type of object as well as fetch a single instance.  It is possible to create a new instance of each, delete an instance, and it is possible to modify `Provider` and `Application`, but not `User`.  There is also an API call for fetching the raw data used by the charts in the Cedexis portal and a number of helper methods which facilitate building a similar filtering interface.  The structure of URL for each operation follows a consistent pattern:

* A list of objects - `GET /<entity type>.json`
* Create an object - `POST /<entity_type>.json`
* Load an object - `GET /<entity-type>/<id>.json`
* Update an object - `PUT /<entity_type>/<id>.json`
* Delete an object - `DELETE /<entity_type>/<id>.json`

where `<entity_type>` is one of `provider`, `application`, or `user` and the `<id>` can be retrieved via the list method.

# Report data

The available values for the reporting filters can be fetched via the following URLs, and more details are available at [[Report Calls]].

```
/report/chart.json
/report/timescale.json
/report/market.json
/report/country.json?market=<id>
/report/autosys.json?country=<id>
/report/application.json
/report/provider.json
/report/probetype.json
```

The URL for requesting report data follows and more details are available in [[Report Data Calls]].

```
/report/data.json
```

All times returned from the API are UTC. 

**Note:** public charts are not documented at the moment, please ask Cedexis for assistance if you wish to query for public charts as seen on /dashboard/public/home.html.

# Response Structure

The API returns all results as JSON.

Every API response has a similar structure. Each response is a JSON dictionary with, at minimum, the following keys:

```json
{
    "method": "get",
    "success": true,
    "wsVersion": "0.1"
}
```

If your method call fails a number of additional fields will be available and the "success" key will have a value of `false`.  The extra fields facilitate the identification of the source of the problem, whether specific to a particular field or global in scope.  The API will also attempt to send back a representation of the object that was submitted.

```json
{
    "method": "String - post",
    "success": "Boolean - True if the request was completed as expected",
    "wsVersion": "String - The version of the WS api used",
    "hasGlobalErrors": "Boolean - Was there a general error unrelated to the fields provided?",
    "hasFieldErrors": "Boolean - Was there a field error?",
    "errors": [
        {
            "code": "String - A error string code",
            "message": "String - A readable error message",
            "rejectedValue": "String - the value that was rejected if a field error",
            "field": "String - The name of the field rejected if a field error"
        },
        …
    ]
}
```