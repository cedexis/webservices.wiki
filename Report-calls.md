## Overview

* [Market - the list of geographic markets](#market)
* [Country - the list of countries](#country)
* [Autosys - the list of autonomous systems (aka networks or ISPs)](#autosys)
* [Timescale - the time scales available along with labels matching the specified locale](#timescale)
* [Provider - the list of providers which can be reported on](#provider)
* [Application - the list of applications which can be reported on](#application)
* [Probetype - the list of probe types available to report on](#probetype)
* [Chart - the list of available queries by category](#chart)


## <a id="market"></a>Market - /report/market.json (GET)

Returns the list of geographic markets.

### Arguments

None

### Example response

```json
{
    "markets": [
        {
            "id": 5,
            "isoCode": "AF",
            "name": "Africa"
        },
        {
            "id": 4,
            "isoCode": "AS",
            "name": "Asia"
        },
        {
            "id": 7,
            "isoCode": "AU",
            "name": "Australia"
        },
        …
    ],
    "method": "get",
    "success": true,
    "wsVersion": "0.1"
}
```

## <a id="country"></a>Country - /report/country.json (GET)

Returns the list of countries.

### Arguments

* **market** - a valid integer id from the [market list](#market)

### Example response

```json
{
    "countries": [
        {
            "id": 270,
            "isoCode": "AX",
            "name": "Aland Islands"
        },
        {
            "id": 6,
            "isoCode": "AL",
            "name": "Albania"
        },
        {
            "id": 1,
            "isoCode": "AD",
            "name": "Andorra"
        },
        …
    ],
    "method": "get",
    "success": true,
    "wsVersion": "0.1"
}
```

## <a id="autosys"></a>Autosys - /report/autosys.json (GET)

Returns the list of autonomous systems (aka networks or ISPs).

### Arguments

* **country** - a avid integer id from the [country list](#country)

### Example response

```json
{
    "asns": [
        {
            "asn": 23458,
            "name": "Denver Health And Hospital Authority"
        },
        {
            "asn": 16992,
            "name": "Denver Online Development"
        },
        {
            "asn": 15147,
            "name": "Department Of Homeland Security"
        },
        {
            "asn": 4193,
            "name": "Department Of Information Services"
        },
    ],
    "method": "get",
    "success": true,
    "wsVersion": "0.1"
}
```

## <a id="timescale"></a>Timescale - /report/timescale.json (GET)

Returns the time scales available along with labels matching the specified locale.

### Arguments

* **locale** - (optional) a valid language or language_country ISO code for a locale. The [[list of supported locales|Account Management Calls#locale]] is also an end point.

### Example response 

```json
{
    "method": "get",
    "success": true,
    "timeFilters": [
        {
            "m": "60 Minutes"
        },
        {
            "H": "24 Heures"
        },
        {
            "D": "30 Jours"
        },
    ],
    "wsVersion": "0.1"
}
```

## <a id="provider"></a>Provider - /report/provider.json (GET)

Returns both the customer's private providers as well as all of the available public providers, organized by category.

**Note:** the id in this list is slightly different than the id in the provider provisioning calls.  This is because the report filter expects an id in the form of `<customer_id>-<provider_id>`.  Both enabled and disabled (aka deleted) providers are visible in this list since a customer may wish to see historical data for a provider that has since been removed from the system.

### Arguments

None

### Example response

```json
{
    "method": "get",
    "privateProviders": [
        {
            "alias": "akamai",
            "enabled": true,
            "key": "10000-564",
            "title": "Akamai"
        },
        {
            "alias": "cotendo",
            "enabled": true,
            "key": "10000-634",
            "title": "Cotendo"
        },
        {
            "alias": "ws_created",
            "enabled": false,
            "key": "10000-766",
            "title": "Web Service Provider"
        },
    ],
    "publicProviderCategories": [
        {
            "id": 3,
            "alias": "cdn",
            "providers": [
                {
                    "alias": "cdx_aka2",
                    "enabled": true,
                    "key": "0-287",
                    "title": "*Akamai-2"
                },
                …
             ],
             …
        },
    "success": true,
    "wsVersion": "0.1"
}
```

## <a id="application"></a>Application - /report/application.json (GET)

Returns the list of applications which can be reported on.

**Note:** the report data method requires application ids in the form of `<customer_id>-<application_id>` and both enabled and disabled applications are visible in the filter list.

### Arguments

None

### Example response

```json
{
    "applications": [
        {
            "description": "uploaded via web service",
            "enabled": true,
            "key": "10000-9",
            "name": "web services test"
        },
        {
            "description": "uploaded via web service next",
            "enabled": false,
            "key": "10000-27",
            "name": "web services test next"
        },
    ],
    "method": "get",
    "success": true,
    "wsVersion": "0.1"
}
```

## <a id="probetype"></a>Probetype - /report/probetype.json (GET)

Returns the list of probe types which can be reported on along with localized string labels for the given locale.

Probe types are the types of measurements taken by Radar. For example, HTTP Round Trip Time is a probe type.

### Arguments

* **locale** - (optional) a valid language or language_country ISO code for a locale. The [[list of supported locales|Account Management Calls#locale]] is also an end point.

### Example response

```json
{
    "method": "get",
    "probeTypes": {
        "0": "HTTP Response Time",
        "1": "HTTP Connect Time",
        "10": "SSL Response Time",
        "11": "SSL Connect Time",
        "12": "SSL Custom",
        "14": "HTTP Throughput",
        "15": "SSL Throughput",
        "2": "HTTP Custom",
        "3": "Availability",
        "5": "RTMP Connect Time",
        "6": "RTMP Buffer",
        "7": "RTMP Throughput"
    },
    "success": true,
    "wsVersion": "0.1"
}
```

## <a id="chart"></a>Chart - /report/chart.json (GET)

Returns the list of available queries, by category. these are identical to the charts that are visible in the Cedexis portal.  The `chart.id` field is required by the `report/data.json` call in order to identify which query to run.  

### Arguments

None

### Example response 

```json
{
    "categories": [
        {
            "charts": [
                {
                    "description": "Where are my visitors coming from?",
                    "id": "radar.requests.by-location.pie",
                    "title": "Radar Traffic by Location",
                    "type": "Pie2D"
                },
                {
                    "description": "How does my traffic vary over time?",
                    "id": "radar.requests.by-location.timeseries",
                    "title": "Radar Traffic over Time",
                    "type": "StackedArea2D"
                }
            ],
            "description": null,
            "id": "radar.traffic",
            "title": "Radar Traffic"
        },
        …
    ],
    "method": "get",
    "success": true,
    "wsVersion": "0.1"
}
```