# `v2015.08.13`
### Rate Limits
Request rate limits, concurrent request limits, and result set size limits are now enforced.  See [v2 Overview](v2 Overview#rate-limiting).

# `v2014.10.02`
### Strict Mode
By default, the API will silently ignore any properties passed in that are unrecognized.  To cause the API to fail fast if you pass in an invalid property (helpful during development and debugging), pass `meta.strict=true` in the query string.  Example:

`/v2/config/referers.json?meta.strict=true`

### Pretty Print Mode
By default, the API returns unformatted JSON.  To cause the API to return pretty printed JSON (helpful during development and debugging), pass `meta.pretty=true` in the query string.  Example:

`/v2/config/referers.json?meta.pretty=true`

# `v2014.01.02`
### Radar Session Data
Radar session data is now available through the API (`/v2/reporting/session.json`).  See [v2 Reporting Endpoints](v2 Reporting Endpoints) for more.

Additionally, the countries and networks reporting endpoints can now return Radar session counts by specifying a `measurementType` of `private_session`.  Examples:

* `/v2/reporting/countries.json?measurementType=private_session`
* `/v2/reporting/networks.json?measurementType=private_session`

# `v2013.12.11`
### OAuth 2.0 Access Token Response
The `access_token` response has been updated to comply with the latest version of the [OAuth 2.0 specification](http://tools.ietf.org/html/draft-ietf-oauth-v2-31#section-4.4.3).  Backwards compatibility with the previous format is maintained.

# `v2013.10.15`
### Sonar Reporting Endpoint
Sonar data is now available through the API.  See [v2 Reporting Endpoints](v2 Reporting Endpoints) for more.

# `v2013.10.09`
### Names in Reporting Endpoint Results
Names for platforms, countries, networks, applications, probe types, etc. are now available natively in the reporting endpoints.  Prior to this, the endpoints only returned numeric data (`countryId=70`), but can now return names (`countryName=France`).  

You can get names by updating the `results` parameter, for example, change `results=countryId,networkId,platformId` to `results=countryName,networkName,platformName`.

See [v2 Reporting Endpoints](v2 Reporting Endpoints) for more.  

### XLS Friendly Date/Time Format
Use `meta.timestamp=excel` when using the XLS reporting results format to generate MS Excel friendly date/times.  See [Request Options](v2 Reporting Endpoints#wiki-requestoptions) for more.

# `v2013.10.03`
### XLS Reporting Results Format
Reporting endpoints now support returning XLS data (in addition to the existing JSON and CSV support).  Just change the file extension in your request to `.xls`.  

# `v2013.09.26`
### Reporting Time Ranges are Shifted Automatically
The `timeRange` passed to the reporting endpoints is now automatically adjusted to account for recent data that may not be fully available yet.  See the `meta.timeRangeAdjust` parameter in [Request Options](v2 Reporting Endpoints#wiki-requestoptions) for more.

# `v2013.09.24`
### New Platforms Reporting Endpoint
A new platforms endpoint ([Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=reporting#!/platforms)) has been added that lists system platforms, such as `*Fallback`, `*Debug`, etc.:

* `/v2/reporting/platforms.json/system`

# `v2013.09.19`
### CSV Reporting Results Format
Reporting endpoints [now support returning CSV data](v2 Reporting Endpoints#wiki-csvresponseformat) (in addition to the existing JSON support).  Just change the file extension in your request from `.json` to `.csv`.  

# `v2013.09.10`
### API URL Changed
The API URL has changed.  

* Old URL: `https://portal.cedexis.com/api`
* New URL: `https://api.cedexis.com/api`

Please update your client code to use the new URL.  

The old URL (`https://portal.cedexis.com/api`) will continue to work for the time being, however it will eventually be retired, at which point all calls to the old URL will return a `404` response code along with an informational message directing you to update your client code to the new URL.
