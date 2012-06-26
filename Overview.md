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

**Note:** public charts are not documented at the moment, please ask Cedexis for assistance if you wish to query for public charts as seen on /dashboard/public/home.html.

The API returns all results as JSON.