The reporting endpoints are used for querying reporting data for both ad hoc and on demand reports.

## Base URL
The base URL for the configuration endpoints is:

### `https://portal.cedexis.com/api/v2/reporting`

## Live Docs
Full method level documentation for the reporting endpoints can be found in the Live Docs.

### [Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting)

# Ad Hoc Reporting Queries
The following base URLs allow you to query Radar, page load time, and Openmix reporting endpoints, respectively.  

* `/v2/reporting/radar.json`
* `/v2/reporting/pageload.json`
* `/v2/reporting/openmix.json`

Each of these URLs has several endpoints that for querying specific data sets.  For example:

`https://portal.cedexis.com/api/v2/reporting/radar.json/performance_by_provider`

Remember, the [Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting) contain a complete listing of the reporting endpoints.  

## Fact Data
Data from all of the above URLs is returned in the same format: as *fact data*.

*Fact data* represents the various *facts* Cedexis collects.  Examples of fact data include Openmix decisions, Radar performance data, and page load time data.  

On this page you'll learn about the [fact data format](#format), which you'll need to understand when parsing the results of reporting queries.  

<a name="format"></a>
## Fact Data Format
All fact data conforms to the same format.  Fact data responses contain the following elements: 

1. [`columns`](#columns)
1. [`facts`](#facts)
1. [`meta`](#meta)

<a name="columns"></a>
##### `columns`
The `columns` element lists the column names in the order that they appear in the `facts` element. 

Example:

```json
  "columns": [
    "providerId",
    "providerName",
    "time",
    "probeTypeId",
    "measurements"
  ], ...
```

<a name="facts"></a>
##### `facts`
The `facts` element contains the fact data. 

Example:

```json
  "facts": [
    [
      287,
      "Akamai (R)",
      "26/07/13 12:08",
      0,
      929
    ],
    [
      287,
      "Akamai (R)",
      "26/07/13 12:09",
      0,
      878
    ],
    [
      287,
      "Akamai (R)",
      "26/07/13 12:10",
      0,
      906
    ],...
```

*Note:* timestamps are represented as `yyyy-MM-ddThh:mm:ssZ` (e.g. `2013-07-24T21:13:34Z`, where `Z` indicates zero timezone offset, or GMT).  You can optionally change this to a [Unix epoch format](http://en.wikipedia.org/wiki/Unix_time) (e.g. `1374700414`) by passing `meta.timestamp=unix` when calling a reporting endpoint.              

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