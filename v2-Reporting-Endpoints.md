The reporting endpoints are used for querying reporting data for both ad hoc and on demand reports.

## Base URL
The base URL for the configuration endpoints is:

### `https://portal.cedexis.com/api/v2/reporting`

## Live Docs
Full method level documentation for the reporting endpoints can be found in the Live Docs.

### [Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting)

# Static Reporting Endpoints
The following base URLs allow you to query Radar, page load time, and Openmix reporting endpoints, respectively, using "pre-canned" queries.  These endpoints are best for getting started quickly, given that their syntax is the most straightforward.  However, they offer limited flexibility in building reporting queries.   

* `/v2/reporting/radar.json`
* `/v2/reporting/pageload.json`
* `/v2/reporting/openmix.json`

Each of these URLs has several endpoints for querying specific data sets.  For example:

`https://portal.cedexis.com/api/v2/reporting/radar.json/performance_by_provider`

The [Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting) contain a complete listing of the reporting endpoints.  

<a name="adhoc"></a>
# Ad-hoc Reporting Endpoints
While the static reporting endpoints are useful for getting started, you may find that you need more flexibility than they provide.  

Documentation coming soon…

<a name="adhoc-results"></a>
## The `results` Parameter 
Documentation coming soon…

# Fact Data
Data from all of the above URLs is returned in the same format: as *fact data*.

*Fact data* represents the various *facts* Cedexis collects.  Examples of fact data include Openmix decisions, Radar performance data, and page load time data.  

On this page you'll learn about the fact data format, which you'll need to understand when parsing the results of reporting queries.  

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
      "2013-07-26T12:51:00Z",
      0,
      1135
    ],
    [
      287,
      "Akamai (R)",
      "2013-07-26T12:52:00Z",
      0,
      1103
    ],
    [
      287,
      "Akamai (R)",
      "2013-07-26T12:53:00Z",
      0,
      1095
    ],...
```

<a name="meta"></a>
##### `meta`
The `meta` element contains various meta data about the request.  **Although this information may be useful for debugging, its format and contents are subject to change.**   

Example:

```json
  "meta": {
    "columnCount": 5,
    "queryName": "radarPerformanceByProvider_ChartData",
    "columns": [
      {
        "dimensions": [
          "providerId",
          "providerName"
        ],
        "facts": []
      },
      {
        "dimensions": [
          "time",
          "probeTypeId"
        ],
        "facts": [
          "measurements"
        ]
      }
    ],
    "rowCount": 61,
    "queryTime": "1.024 s"
  }
```
 
<a name="requestoptions"></a>
# Request Options
The following options can be specified when running reporting queries:

* `meta.timestamp` - determines the date/time format used when returning results.  Options:
    * `ISO8601` (default) - returns date/time formats using [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601), like `yyyy-MM-ddThh:mm:ssZ` (e.g. `2013-07-24T21:13:34Z`, where `Z` indicates zero timezone offset, or GMT)
    * `unix` - returns date/time formats in the [Unix epoch format](http://en.wikipedia.org/wiki/Unix_time) (e.g. `1374700414`)