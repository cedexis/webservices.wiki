Radar, Openmix, Sonar, Fusion, and Alerts configuration is performed through the configuration endpoints.

## Base URL
The base URL for the configuration endpoints is:

### `https://api.cedexis.com/api/v2/config`

## Live Docs
Full method level documentation for the configuration endpoints can be found in the Live Docs.

### [Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=config)

# Fusion Purge

<a name="invoke_a_purge"></a>
### List purge-able Fusion platforms

```
curl -H 'Authorization: Bearer <token>' \
	https://api.cedexis.com/api/v2/config/fusion/purge.json
```

```json
{
  "c40df5": {
    "service": "Edgecast",
    "identifier": "***********"
  },
  "07a893": {
    "service": "CDNetworks",
    "identifier": "*****************"
  }
}
```