*Fact data* represents the various *facts* Cedexis collects.  Examples of fact data include Openmix decisions, Radar performance data, and page load time data.  Fact data is complementary to [[Dimension Data|v2 Accessing Dimension Data]].

## Endpoints
The following is a complete list of all of the fact data endpoints, grouped by concept. 

* [Openmix](#openmix)
* [Radar](#radar)
* [Page Load](#pageload)

*Note: HTTP verbs precede the endpoint URIs to indicate the HTTP request method associated.  Only `GET` is supported.*

*Note: all endpoints listed below are relative to* `/api/v1`.  For example, to use the `/openmixfacts.json` endpoint, the complete URI would be `https://portal.cedexis.com/api/v1/openmixfacts.json`

<a name="openmix"></a>
# Openmix
`GET /openmixfacts.json` - returns Openmix decision data TODO add more detail

<a name="radar"></a>
# Radar
`GET /radarfacts.json` - returns Radar measurement data TODO add more detail

<a name="pageload"></a>
# Page Load
`GET /pageloadfacts.json` - returns page load data TODO add more detail

<a name="nextsteps"></a>
# Next Steps
Now that you have a general understanding of the [[Dimension Data|v2 Accessing Dimension Data]] and fact data available from the API, you can learn more about the various endpoints by learning how to use the [[Live Docs|v2 Live Docs]].