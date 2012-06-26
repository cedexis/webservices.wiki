## Overview

* [Data](#data)

## <a id="data"></a>Data - /report/data.json (GET)

### Arguments

* **chart** - (Required) the id of the chart whose query you are requesting
* **market** - (Optional unless country is specified) a market id from the [[market list|Report Calls#wiki-market]]
* **country** - (Optional unless autosys is specified) a country id from the [[country list|Report Calls#wiki-country]]
* **autosys** - (Optional) an autosys id from the [[autosys list|Report Calls#wiki-autosys]]
* **timescale** - (Optional - defaults to H) a timescale key from the [[timescale dictionary|Report Calls#wiki-timescale]]
* **providers** - (Optional) a provider id from the [[providers list|Report Calls#wiki-provider]]. To specify multiple providers include the providers in a comma separated list like: `01-1200,01-4411,01-12011`.
* **applications** - (Optional, multiple) an application id from the [[applications list|Report Calls#wiki-application]].  To specify multiple applications, include the applications parameter multiple times.
* **probetype** - (Optional) a probe type key from the [[probe type dictionary|Report Calls#wiki-probetype]]
* **locale** - (Optional) a valid language or language_country ISO code for a locale from the [[list of supported locales|Account Management Calls#wiki-locale]].

### Response

```json
{
    "data": [],
    "description": "Where are my visitors coming from?",
    "id": "radar.requests.by-location.pie",
    "method": "get",
    "success": true,
    "title": "Radar Traffic by Location",
    "type": "Pie2D",
    "wsVersion": "0.1"
}
```

`data` is a list of dictionaries where each dictionary represents one row of data.