The reporting endpoints are used for querying reporting data for both ad hoc and on demand reports.

## Base URL
The base URL for the reporting endpoints is:

### `https://api.cedexis.com/api/v2/reporting`

## Live Docs
Full method level documentation for the reporting endpoints can be found in the Live Docs.

### [Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting)

<a name="adhoc"></a>
# Reporting Endpoints
Use the following URLs to query Radar, page load time (PLT), Openmix, and Sonar data:

* [`/v2/reporting/radar.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/radar)
* [`/v2/reporting/session.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/session)
* [`/v2/reporting/plt.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/plt)
* [`/v2/reporting/openmix.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/openmix)
* [`/v2/reporting/sonar.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/sonar)

These endpoints all accept several parameters, all of which are documented in the Live Docs.  However, this guide gives special attention to the `results` parameter.  Additionally, the format of the response is detailed below as well. 

<a name="adhoc-results"></a>
## The `results` Parameter
The `results` parameter is the most dynamic part of the reporting query you'll create.  You'll use the `results` parameter to specify the values you want back, how results are grouped and sorted, and more.  `results` is made up of 1 or more **groupings**.

Overview:

* **Dimension**: a column, such as `countryId`, `platformId`, `time`, etc.
* **Fact**: a calculated value, such as `mean`, `percentile_50`, `availability`, etc.
* **Grouping**: a single **dimension** with various **options**, followed by 0 or more **facts** (like SQL's `GROUP BY`)

#### Groupings
The `results` parameter contains a comma delimited list of **up to 3** groupings:

```
grouping1,grouping2,...
```

Where a single *grouping* is defined as:

```
dimension[options],fact1,fact2...,factN
```

It's helpful to think of each grouping as similar to SQL's `GROUP BY`.  For example, `results=countryId,networkId,probeTypeId,mean` is roughly analogous to SQL like `SELECT countryId, networkId, probeTypeId, mean ... GROUP BY countryId, networkId, probeTypeId`.

#### Dimensions

…and `dimension` is one of:

* `countryId`/`countryName`: a country ID or name from [`/v2/reporting/countries.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/countries)
* `networkId`/`networkName`: a network ID or name from [`/v2/reporting/networks.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/networks)
* `time`: the time of the measurement (ISO8601 format)
* `applicationId`/`applicationName`: an Openmix application ID or name from [`/v2/reporting/applications/dns.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/dns)
* `probeTypeId`/`probeTypeName`: a probe type ID or name from [`/v2/reporting/probetypes.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/probetypes)
* `platformId`/`platformName`: a platform ID or name from [`/v2/reporting/platforms.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/platforms)
* `browserFamilyId`/`browserFamilyName`: a browser family ID or name from [`/v2/reporting/useragents.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/useragents)
* `browserVersionId`/`browserVersionName`: a browser version ID or name from [`/v2/reporting/useragents.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/useragents)
* `osId`/`osName`: an OS ID or name from [`/v2/reporting/useragents.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/useragents)
* `refererUri`: the URI of the referer

Example: group by country, then network

```
results=countryId,networkId
          |          |
         dimension1  |
                    dimension2
```

##### Dimension/Endpoint Compatibility Reference
Endpoint       | `marketId`/`marketName` | `countryId`/`countryName` | `regionId`/`regionName` | `stateId`/`stateName` | `networkId`/`networkName` | `time` | `platformId`/`platformName` | `probeTypeId`/`probeTypeName` | `browserFamilyId`/`browserFamilyName` | `browserVersionId`/`browserVersionName` | `osId`/`osName` | `refererUri` |  `applicationId`/`applicationName`
---            | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
`radar.json`   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | | | | | 
`session.json` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  | | | | | | 
`plt.json`     | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  | ✓ | ✓ | ✓ | ✓ | ✓ | 
`openmix.json` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | | | | | ✓
`sonar.json`   |  |  |  |  |  | ✓ | ✓ | | | | | | 

#### Options
…and `[options]` (optional) is a bracket enclosed semicolon delimited list of properties for a given grouping.  `[options]` can be any combination of:

* `limit`: the maximum number of results to return for the grouping
* `offset`: the number of results to skip in this grouping (using this in combination with `limit` allows for easy pagination)
* `sort`: a `fact` (see below) and a sort order (`asc` or `desc`), separated by a space (e.g. `measurements desc`), to sort the grouping by
* `rowCount`: if true, indicates that the row count for each subset of this grouping should be returned in the `meta` portion of the response

Example: top 10 networks in the top 5 countries

```
results=countryId[limit:5;sort:measurements desc],networkId[limit:10;sort:measurements desc]
         |                |                          |                   |
        dimension1        |                      dimension2              |
                   dimension1 options                             dimension2 options
```

#### Facts
…and `factN` (optional) is one or more of (from [`/v2/reporting/statistics.json`](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/statistics)):

* `measurements`: measurement count (includes all successes, fails, and timeouts)
* `mean`: simple mean
* `std_dev`: standard deviation
* `availability`: probe success rate (successes / (successes + fails + timeouts))
* `percentile_10`, `percentile_25`, `percentile_50`, `percentile_75`, `percentile_95`: Nth percentile.  Percentile results are always ordered such that lower percentiles (`percentile_10` being lower than `percentile_95`) represent better/more preferable results.  e.g., it doesn't matter if you want to know the worst RTT (where a lower value is better) or the worst HTTP Throughput (where a higher value is better) - use `percentile_99` in both cases. 
* `up`, `down`: up/down measurement counts (Sonar only)

Example: lower quartile and median by country, then mean by network

```
results=countryId,percentile_25,percentile_50,networkId,mean
         |                |               |       |        |
        dimension1        |               |    dimension2  |
                1st fact for dimension 1  |          1st fact for dimension 2
                                          | 
                                 2nd fact for dimension 1
```

It's worth noting that, apart from measurement counts, no meaningful statistics can be retrieved without limiting the probe type IDs (by providing only a single value to `probeTypeIds`) or grouping by the probe type ID (include `probeTypeId` in the `results` parameter).  Simply put, it doesn't make sense to look at the 50th percentile for more than one probe type at a time, because each probe type is different from the next.

##### Fact/Endpoint Compatibility Reference

Endpoint       | `measurements` | `mean` | `std_dev` | `availability` | `percentile_N` | `up`/`down`
---            | :---: | :---: | :---: | :---: | :---: | :---: 
`radar.json`   | ✓\* | ✓ | ✓ | ✓ | ✓ |
`session.json` | ✓ | | |  | | 
`plt.json`     | ✓ | ✓ | ✓ |  | ✓ |
`openmix.json` | ✓ | | | | |
`sonar.json`   | ✓ | | | ✓ | | ✓

\* *only when `measurementSource` == `private`*

### A Note on `availability`
In the V2 API, availability is not treated as a probe type (you may remember that the old probe type ID for availability was `3`), but as a fact, just like `measurements`, `mean`, or `percentile_50`.  This means you can get the availability score for a specific probe type (like Connect Time: `probeTypeIds=1`). 

Here's a convenient lookup table to help you determine which `probeTypeId` to use to calculate availability:

To calculate this availability: | HTTP | RTMP | SSL | Mobile HTTP | Mobile SSL
--- | --- | --- | --- | --- | ---
Set `probeTypeIds` to: | `1` | `5` | `11` | `21` | `28`

For example, to calculate SSL availability, use `probeTypeIds=11`.

Given that availability is computed per probe type, it doesn't make sense to ask for availability grouped by multiple probe types (`probeTypeIds=1,5,11...&results=platformId,availability`).  Instead, ensure the `results` parameter includes either `probeTypeId` or `probeTypeName`, which will give an availability score per probe type: (`probeTypeIds=1,5,11...&results=platformId,probeTypeId,availability`).

### The `timeRange` Parameter
The `timeRange` parameter lets you specify a time range either relatively or absolutely.

Relative `timeRange`s:

* `last_N_[minutes|hours|days|months]` - e.g. `last_30_minutes`, `last_5_days`
* `[minute|hour|day|month]_to_date` - e.g. `month_to_date`, `hour_to_date`
* `N_to_M_[minutes|hours|days|months]_ago` - e.g. `1_to_4_hours_ago`, `7_to_14_days_ago`
* `yesterday`
* `today`

Absolute `timeRange`s:

* `YYYY-MM-DDThh:mm:ssZ/YYYY-MM-DDThh:mm:ssZ` - ISO8601 format, e.g. `2013-01-01T00:00:00Z/2013-01-31T23:59:59Z` (includes all of January, 2013)
* `ssssssssss/ssssssssss` - Unix epoch format, e.g. `1356998400/1359676800` (includes all of January, 2013)

All times are UTC.

### PUTting\* It All Together
\* *RESTful web services pun intended*

Here are some examples that hopefully help ground the concepts...

*Note: in the examples below, the URLs are broken onto multiple lines for readability.*

*Note: if you want to paste these into your browser to run them instead of using the command line: a) ensure you are logged into the portal and b) replace `/api/` with `/portalapi/` in the URLs below.*

#### Example: HTTP Response Time Statistics
Median (`percentile_50`) HTTP response time (`probeTypeIds=0`) for the top 10 networks in the top 5 countries measured by the Radar community (`measurementSource=community`) in the last 60 minutes (`timeRange=last_60_minutes`):

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' \
    "https://api.cedexis.com/api/v2/reporting/radar.json?
      probeTypeIds=0&measurementSource=community&timeRange=last_60_minutes&
      results=countryId[limit:5;sort:measurements+desc],networkId[limit:10;sort:measurements+desc],percentile_50"
```

*Tip*: Think of the above as roughly equivalent to this SQL:

```sql
SELECT countryId, networkId, percentile_50
FROM ...
WHERE ...
GROUP BY countryId, networkId
```

#### Example: Top 25 Most Available Platforms
Top 25 most available platforms accessed via Comcast (`networkIds=7922`) in the USA (`countryIds=223`) in the past 7 days (`timeRange=last_7_days`). Availability is calculated using HTTP connect time (`probeTypeIds=1`):

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' \
    "https://api.cedexis.com/api/v2/reporting/radar.json?
      probeTypeIds=1&countryIds=223&networkIds=7922&measurementSource=community
      &timeRange=last_7_days
      &results=platformId[limit:25;sort:availability+desc],availability"
```

#### Example: HTTP Throughput Statistics
Mean, median, upper and lower quartile and standard deviation for Akamai (R) (`platformIds=287`) HTTP throughput (`probeTypeIds=1`) in France (`countryIds=70`) for each of the past 24 hours (`timeRange=last_24_hours`):

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' \
    "https://api.cedexis.com/api/v2/reporting/radar.json?
      platformIds=287&probeTypeIds=14&countryIds=70&measurementSource=community
      &timeRange=last_24_hours
      &results=platformId,time,mean,percentile_25,percentile_50,percentile_75,std_dev"
```

#### Example: Month to Date Measurement Count
Calls for Radar, PLT, Openmix, and Sonar are all very similar.  In addition, you have two choices - do you want a quick estimation of the month to date count that does not take into account the most recent hours of the current date, or do you want an up to the minute month to date count?  If the latter, you'll need to sum the results from each of three queries (day, hour, and minute scale).

##### Radar Month To Date
Month to date, excluding most recent hours:

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/radar.json?measurementSource=private&results=customerId,measurements&timeRange=month_to_date"
```

Month to date, including up to the minute results:

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/radar.json?measurementSource=private&results=customerId,measurements&timeRange=month_to_date"

curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/radar.json?measurementSource=private&results=customerId,measurements&timeRange=day_to_date"

curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/radar.json?measurementSource=private&results=customerId,measurements&timeRange=hour_to_date"
```

##### PLT Month To Date
Month to date, excluding most recent hours:

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/plt.json?timeRange=month_to_date&results=customerId,measurements"
```

Month to date, including up to the minute results:

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/plt.json?results=customerId,measurements&timeRange=month_to_date"

curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/plt.json?results=customerId,measurements&timeRange=day_to_date"

curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/plt.json?results=customerId,measurements&timeRange=hour_to_date"
```

##### Openmix Month To Date
Month to date, excluding most recent hours:

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/openmix.json?timeRange=month_to_date&results=customerId,measurements"
```

Month to date, including up to the minute results:

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/openmix.json?results=customerId,measurements&timeRange=month_to_date"

curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/openmix.json?results=customerId,measurements&timeRange=day_to_date"

curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/openmix.json?results=customerId,measurements&timeRange=hour_to_date"
```

##### Sonar Month To Date
Month to date, excluding most recent hours:

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/sonar.json?timeRange=month_to_date&results=customerId,measurements"
```

Month to date, including up to the minute results:

```
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/sonar.json?results=customerId,measurements&timeRange=month_to_date"

curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/sonar.json?results=customerId,measurements&timeRange=day_to_date"

curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' "https://api.cedexis.com/api/v2/reporting/sonar.json?results=customerId,measurements&timeRange=hour_to_date"
```

## Response Format
Data from all of the above URLs is returned in the same format: as *fact data*.

*Fact data* represents the various *facts* Cedexis collects, grouped by *dimensions*.  Examples of fact data include Openmix measurement counts, Radar mean response time, and PLT standard deviation.  

<a name="format"></a>
### Fact Data Format
All fact data conforms to the same format.  Fact data responses contain the following top level elements: 

1. [`columns`](#columns)
1. [`facts`](#facts)
1. [`meta`](#meta)

<a name="columns"></a>
##### `columns`
The `columns` element lists the column names in the order that they appear in the `facts` element. 

Example:

```json
  "columns": [
    "platformId",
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
      "2013-07-26T12:51:00Z",
      0,
      1135
    ],
    [
      287,
      "2013-07-26T12:52:00Z",
      0,
      1103
    ],
    [
      287,
      "2013-07-26T12:53:00Z",
      0,
      1095
    ],...
```

<a name="meta"></a>
##### `meta`
The `meta` element contains various meta data about the request.  **Although this information may be useful for debugging, its format and contents are subject to change.  Please do not depend on values in the `meta` element as there is no guarantee that the format/contents will not change unexpectedly and without notice.**   

Example:

```json
  "meta": {
    "columnCount": 5,
    "queryName": "radarPerformanceByPlatform_ChartData",
    "columns": [
      {
        "dimensions": [
          "platformId",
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

<a name="csvresponseformat"></a>
### CSV and XLS Response Format
As of `v2013.10.01`, any reporting endpoint that returns fact data also supports a CSV and XLS response content type.  Just change the file extension in your request from `.json` to `.csv` or `.xls`:

```
// returns a JSON response
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' \
    "https://api.cedexis.com/api/v2/reporting/radar.json?
      probeTypeIds=0&timeRange=last_60_minutes&
      results=countryId,percentile_50"

// returns a CSV response
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' \
    "https://api.cedexis.com/api/v2/reporting/radar.csv?
      probeTypeIds=0&timeRange=last_60_minutes&
      results=countryId,percentile_50"

// returns a XLS response
curl --globoff -H 'Authorization: Bearer <YOUR BEARER TOKEN>' \
    "https://api.cedexis.com/api/v2/reporting/radar.xls?
      probeTypeIds=0&timeRange=last_60_minutes&
      results=countryId,percentile_50"
```

Additionally, you can specify the `meta.filename` parameter to alter the name of the file returned (see [Request Options](#wiki-requestoptions) for more).

<a name="retention"></a>
# Data Retention Periods
Reporting data is available in 3 time scales:

Time Scale | Retention Period
---        | :---: 
Minute     | 1 hour
Hour       | 2 days
Day        | 2 months

In other words, you can query the most recent hour of minute-scale data, the most recent 2 days of hour-scale data, and the most recent 2 months of day-scale data.

The time scale used is a function of the `timeRange` specified.  Examples:

* `timeRange=last_60_minutes` or `timeRange=last_1_hours` - minute-scale
* `timeRange=last_120_minutes` or `timeRange=last_2_hours` - hour-scale
* `timeRange=last_24_hours` or `timeRange=last_1_days` - hour-scale
* `timeRange=last_49_hours` - day-scale
* `timeRange=last_30_days` - day-scale

The above examples cover relative `timeRange`s, however you can also specify an absolute `timeRange` like `2013-10-12T12:10:00Z/2013-10-12T12:20:00Z`.  Specifying an absolute `timeRange` from 3 days past that only encompasses 10 minutes will use day-scale data, as the hour- and minute-scale data for that `timeRange` will have since expired. 

<a name="requestoptions"></a>
# Request Options
The following options can be specified when making requests to the reporting endpoints:

* `meta.timestamp` - determines the date/time format used when returning results.  Options:
    * `iso8601` (default) - returns date/time formats using [ISO 8601](http://en.wikipedia.org/wiki/ISO_8601), like `yyyy-MM-ddThh:mm:ssZ` (e.g. `2013-07-24T21:13:34Z`, where `Z` indicates zero timezone offset, or GMT)
    * `unix` - returns date/time formats in the [Unix epoch format](http://en.wikipedia.org/wiki/Unix_time) (e.g. `1374700414`)
    * `excel` - returns date/time formats in an Excel friendly format (helpful if exporting directly to Excel using the `.xls` endpoints)
* `meta.filename` - useful when requesting [CSV results](#wiki-csvresponseformat).  Sets the `Content-Disposition` header of the response.  Example:
    * `meta.filename=my_results.csv`
* `meta.timeRangeAdjust` - determines how the `timeRange` is adjusted.  It takes a few minutes for the dust to settle when importing fresh data.  That is, requesting the most recent few minutes of data may give you inaccurate results.  Therefore, the `timeRange` is automatically adjusted back (up to a few minutes) to account for this.  Both the start and end times are adjusted by default, and the adjustment only happens if the `timeRange` specified overlaps with the dust settling period.  This behavior can be overridden with:
    * `meta.timeRangeAdjust=end` - only adjust the end time, leave the start time as-is
    * `meta.timeRangeAdjust=none` - does not adjust the time range at all 

# Migrating from Deprecated Reporting Endpoints
During the beta period of the V2 API, there were a plethora of reporting endpoints available.  They have since been deprecated in favor of the [more flexible reporting endpoints](#wiki-adhoc) mentioned above.  However, the full functionality (and more!) of the deprecated endpoints is available in the new endpoints.  

Below is a list of the deprecated endpoints along with the call to the new endpoint needed to get the same results.

All of the parameters from the deprecated endpoints (`countryIds`, `platformIds`, `probeTypeIds`, etc.) are the same, with the exception of the new `timeRange` parameter.  `timeRange` understands many words (like `yesterday`, `last_60_minutes`, `month_to_date`, etc.) and standard formats (ISO8601, Unix epoch).  See the [Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting) for more details on `timeRange`.

### Openmix


Deprecated Call | New Call
---            | ---
`/v2/reporting/openmix.json/decisions_by_country` | `/v2/reporting/openmix.json?results=platformId,time,measurements`

### PLT
Deprecated Call | New Call
---            | ---
`/v2/reporting/plt.json/time_by_country`         | `/v2/reporting/plt.json?results=countryId,time,probeTypeId,[your statistic]`
`/v2/reporting/plt.json/time_by_country/table`   | `/v2/reporting/plt.json?results=countryId,probeTypeId,[your statistic],measurements`
`/v2/reporting/plt.json/time_in_a_country`       | `/v2/reporting/plt.json?results=countryId,time,probeTypeId,[your statistic]`
`/v2/reporting/plt.json/time_in_a_country/table` | `/v2/reporting/plt.json?results=networkId,probeTypeId,[your statistic],measurements`
`/v2/reporting/plt.json/variance`                | `/v2/reporting/plt.json?results=probeTypeId,percentile_10,percentile_25,percentile_50,percentile_75,percentile_95`
`/v2/reporting/plt.json/variance/table`          | `/v2/reporting/plt.json?results=probeTypeId,percentile_10,percentile_25,percentile_50,percentile_75,percentile_95,measurements`

### Radar
Deprecated Call | New Call
---            | ---
`/v2/reporting/radar.json/traffic_by_country` | `/v2/reporting/radar.json?results=countryId,time,probeTypeId,measurements`
`/v2/reporting/radar.json/traffic_by_country/table` | `/v2/reporting/radar.json?results=countryId,probeTypeId,measurements`
`/v2/reporting/radar.json/traffic_in_a_country` | `/v2/reporting/radar.json?results=platformId,networkId,time,probeTypeId,measurements`
`/v2/reporting/radar.json/traffic_in_a_country/table` | `/v2/reporting/radar.json?results=networkId,probeTypeId,measurements`
`/v2/reporting/radar.json/performance_by_platform` | `/v2/reporting/radar.json?results=platformId,time,probeTypeId,[your statistic]`
`/v2/reporting/radar.json/performance_by_platform/table` | `/v2/reporting/radar.json?results=platformId,probeTypeId,[your statistic]`
`/v2/reporting/radar.json/variance_by_platform` | `/v2/reporting/radar.json?results=platformId,probeTypeId,percentile_10,percentile_25,percentile_50,percentile_75,percentile_95`
`/v2/reporting/radar.json/variance_by_platform/table` | `/v2/reporting/radar.json?results=platformId,probeTypeId,percentile_10,percentile_25,percentile_50,percentile_75,percentile_95,measurements,mean,std_dev`
`/v2/reporting/radar.json/performance_by_country_for_a_platform` | `/v2/reporting/radar.json?results=countryId,time,probeTypeId,[your statistic]`
`/v2/reporting/radar.json/performance_by_country_for_a_platform/table` | `/v2/reporting/radar.json?results=countryId,probeTypeId,[your statistic]`
`/v2/reporting/radar.json/variance_by_country_for_a_platform` | `/v2/reporting/radar.json?results=countryId,probeTypeId,percentile_10,percentile_25,percentile_50,percentile_75,percentile_95`
`/v2/reporting/radar.json/variance_by_country_for_a_platform/table` | `/v2/reporting/radar.json?results=countryId,probeTypeId,percentile_10,percentile_25,percentile_50,percentile_75,percentile_95,measurements,mean,std_dev`