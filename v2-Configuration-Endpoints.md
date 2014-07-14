Radar, Openmix, Sonar, Fusion, and Alerts configuration is performed through the configuration endpoints.

## Base URL
The base URL for the configuration endpoints is:

### `https://api.cedexis.com/api/v2/config`

## Live Docs
Full method level documentation for the configuration endpoints can be found in the Live Docs.

### [Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=config)

## Openmix Applications

### Quickstart Applications

Quickstart apps (`/v2/config/applications/dns.json/quickstart`) require the `type` field to be one of the following:

* `STATIC_ROUTING`
* `RT_HTTP_PERFORMANCE`
* `RR_PURE_WEIGHTED`

Example:

```json
{
    "type": "RT_HTTP_PERFORMANCE",
    "description": "desc",
    "fallbackCname": "example.com",
    "name": "my QS app",
    "platforms": [
        {
            "cname": "another.example.com",
            "handicapMs": 0,
            "id": 1234,
            "weight": 0
        }
    ]
}
```

Note: make sure you specify the `type` field when updating (`PUT`) apps as well.