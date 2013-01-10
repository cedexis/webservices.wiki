*Dimension data* represents the various *dimensions* of your Cedexis data.  Examples of dimension data include your Openmix applications, your configured platforms, geographic data like continents/subcontinents/countries/networks, measurement types like the various probe types, page load components, and user agents.  Think of dimension data as all of the data *except* the actual measurements (that data is [[Fact Data|v2 Accessing Fact Data]]).

## Endpoints
The following is a complete list of all of the dimension data endpoints, grouped by concept.

* [Openmix](#openmix)
* [Radar](#radar)
* [Geographic](#geographic)
* [Measurements](#measurements)
* [General](#general)

*Note: HTTP verbs precede the endpoint URIs to indicate the HTTP request method associated.  Currently only `GET` is supported.*

*Note: all endpoints listed below are relative to* `/api/v2`.  For example, to use the `/platforms.json` endpoint, the complete URI would be `https://portal.cedexis.com/api/v2/platforms.json`

<a name="openmix"></a>
# Openmix
* `GET /applications.json` - lists the details of your configured Openmix applications

<a name="radar"></a>
# Radar
* `GET /platforms.json` - lists the details of your configured platforms

<a name="geographic"></a>
# Geographic
* `GET /continents.json` - lists all continents
* `GET /subcontinents.json` - lists all subcontinents
* `GET /countries.json` - lists all countries
* `GET /networks.json` - lists all networks (ASNs)

<a name="measurements"></a>
# Measurements
* `GET /probetypes.json` - lists all Radar probe types
* `GET /pageloadcomponents.json` - lists all components of page load time
* `GET /statistics.json` - lists available statistics names
* `GET /useragents.json` - lists available user agents

<a name="general"></a>
# General
* `GET /customers.json` - returns information about your account
* `GET /system.json/ping` - pings the API (metadata method)
* `GET /system.json/version` - returns the API version (metadata method)

<a name="conventions"></a>
# Conventions
The API supports some conventions to make working with the dimensional endpoints easier.

* [Searching](#searching)

<a name="searching"></a>
## Searching
For a given dimension endpoint (say, `/networks.json`), `GET`ing the root of the endpoint and passing a parameter named `q` will result in a simple search.  Only data the matches the search string that you provide will be returned.

Example: `GET /applications.json?q=foo` would only return applications containing "foo" in their name or other text.

*Note: not all endpoints support this functionality.  Consult the [[Live Docs|v2 Live Docs]] to learn which endpoints support searching.*

<a name="nextsteps"></a>
# Next Steps
Now that you have a general understanding of the dimension data available from the API, you can proceed to [[Accessing Fact Data|v2 Accessing Fact Data]] to learn how to access all of the measurement data available from the API.

See the [[Live Docs|v2 Live Docs]] you'd like learn how to get more documentation regarding specific dimension endpoints.