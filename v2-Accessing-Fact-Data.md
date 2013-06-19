*Fact data* represents the various *facts* Cedexis collects.  Examples of fact data include Openmix decisions, Radar performance data, and page load time data.  Fact data is complementary to [[Dimension Data|v2 Accessing Dimension Data]].

On this page you'll learn about the [fact data format](#format), the [various fact data endpoints](#endpoints) that are available, and [request options](#requestoptions).

<a name="format"></a>
## Fact Data Format
All fact data conforms to the same format.  Fact data responses contain two high level elements: 

1. [`columns`](#columns)
1. [`facts`](#facts)

<a name="columns"></a>
##### `columns`
The `columns` element lists the column types in the order that they appear in the `facts` element. 

Note that, since `columns` is an unordered map, the order of the `dimensions` and `facts` fields are not guaranteed to be consistent.  However, the `facts` arrays (see below) **always** order the columns as `dimensions` first, `facts` second. 

Example:

```json
"columns": {
    "dimensions": [
        "platformId",
        "probeTypeId",
        "countryId",
        "timestamp"
    ],
    "facts": [
        "count",
        "percentile5",
        "percentile50",
        "percentile95"
    ]
}
```

<a name="facts"></a>
##### `facts`
The `facts` contains the fact data.  The meaning of each array element can be determined the mappings from the `columns.dimensions` and `columns.facts` elements.  Each result row is held in an array (`facts` is a 2 dimensional array).

Note that timestamps are represented by the number of seconds since "the epoch", namely January 1, 1970, 00:00:00 GMT.  In the example below, the timestamp is `1351027997` (aka Tue Oct 23 22:33:17 GMT 2012).  

Example:

```json
"facts": [
    [
        2213,
        0,
        103,
        1351027997,
        931,
        5,
        50,
        95
    ],
    [
        ...
    ]
]
```

## Complete Fact Data Example
Here's a complete example of the JSON response data when querying any facts (this example only contains one `facts` array element - in real life, the `facts` array would usually be much larger):

```json
{
    "columns": {
        "dimensions": [
            "platformId",
            "probeTypeId",
            "countryId",
            "timestamp"
        ],
        "facts": [
            "count",
            "percentile5",
            "percentile50",
            "percentile95"
        ]
    },
    "facts": [
        [
            2213,
            0,
            103,
            1351027997,
            931,
            5,
            50,
            95
        ]
    ]
}
```
<a name="endpoints"></a>
## Endpoints
The following is a complete list of all of the fact data endpoints.

* [Openmix](#openmix)
* [Radar](#radar)
* [Page Load](#pageload)

*Note: HTTP verbs precede the endpoint URIs to indicate the HTTP request method associated.  Only `GET` is supported.*

*Note: all endpoints listed below are relative to* `/api/v2`.  For example, to use the `/openmixfacts.json` endpoint, the complete URI would be `https://portal.cedexis.com/api/v2/openmixfacts.json`

<a name="openmix"></a>
# Openmix
`GET /openmixfacts.json` - returns Openmix decision data TODO add more detail

<a name="radar"></a>
# Radar
`GET /radarfacts.json` - returns Radar measurement data TODO add more detail

<a name="pageload"></a>
# Page Load
`GET /pageloadfacts.json` - returns page load data TODO add more detail

<a name="requestoptions"></a>
# Request Options
The following options can be specified:

* `meta.dateTimeFormat` - determine the date/time format used when returning results.  Valid values:
    * `simple` - returns date/time formats as `DD/MM/YY HH24:MI`
    * `unix` - returns date/time formats in the Unix format (seconds since Unix epoch)

<a name="nextsteps"></a>
# Next Steps
Now that you have a general understanding of the [[Dimension Data|v2 Accessing Dimension Data]] and fact data available from the API, you can learn more about the various endpoints by learning how to use the [[Live Docs|v2 Live Docs]].