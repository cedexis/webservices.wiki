## Overview

Note that "providers" are referred to as "platforms" in the Cedexis portal UI.

* [List providers](#list)
* [Create a provider](#create)
* [Load a provider](#load)
* [Update a provider](#update)
* [Delete a provider](#delete)

## <a id="list"></a>List - /provider.json (GET)

### Arguments

None

### Example Response

```json
{
    "method": "get",
    "success": true,
    "wsVersion": "0.1",
    "providers": [
        {
            "archetype": "COTENDO",
            "archetypeId": 33,
            "created": 1281350185851,
            "displayName": "Cotendo",
            "fusionConfig": {
                "enabled": false,
                "fusionProviderAccount": null
            },
            "id": "634",
            "modified": 1284705178379,
            "nickName": "cotendo",
            "owner": 10000,
            "pulseConfig": {
                "enabled": false,
                "liveRateSeconds": 60,
                "liveUrl": null,
                "loadRateSeconds": 60,
                "loadUrl": null
            },
            "radarConfig": {
                "customSecureUrl": null,
                "customUrl": null,
                "enabled": true,
                "primeSecureUrl": null,
                "primeUrl": null,
                "rttSecureUrl": null,
                "rttUrl": null,
                "usePublicData": true,
                "weight": 10,
                "xlSecureUrl": null,
                "xlUrl": null
            }
        },
        {
            "archetype": "AKAMAI",
            "archetypeId": 287,
            "created": 1290157515252,
            "displayName": "Akamai Provider",
            "fusionConfig": {
                "enabled": true,
                "fusionProviderAccount": {
                    "accessKey": null,
                    "code": null,
                    "customerId": null,
                    "domain": null,
                    "password": "dummy_pass",
                    "siteId": null,
                    "username": "dummy_test"
                }
            },
            "id": "760",
            "modified": 1290202203936,
            "nickName": "akamai_nickname",
            "owner": 10000,
            "pulseConfig": {
                "enabled": true,
                "liveRateSeconds": 300,
                "liveUrl": "http://my.domain.com/alive.html",
                "loadRateSeconds": 60,
                "loadUrl": null
            },
            "radarConfig": {
                "customSecureUrl": null,
                "customUrl": null,
                "enabled": true,
                "primeSecureUrl": null,
                "primeUrl": null,
                "rttSecureUrl": null,
                "rttUrl": "http://some.akamai.cname/object.html",
                "usePublicData": false,
                "weight": 3,
                "xlSecureUrl": null,
                "xlUrl": null
            }
        },
    ]
}
```

## <a id="create"></a>Create - /provider.json (PUT)

### Arguments

Same as returned structure.  Use dotted syntax for nested objects, e.g. `fusionConfig.fusionProviderAccount.username`.  It is not necessary to submit the read-only arguments (as specified in the object structure section) and your submitted value will be overwritten by the provided value.  `Provider` is a complicated structure.  

### Important Notes

* If you wish to use the public measurements of a CDN directly supported by Cedexis you must set `archetypeId` to the id of the provider you are aliasing and set `radarConfig.usePublicData` to `true`.
* If you do not have `usePublicData` enabled, you must provide at least one URL for measurement.
* Similarly, if you wish to enable Fusion for a provider that provider must have a valid `archetypeId` and it must be one of:
  * **287** - Akamai
  * **233** - Ankeena
  * **25** - CDNetworks
  * **33** - Cotendo
  * **24** - Edgecast
  * **18** - Highwinds
  * **20** - Limelight
  * **23** - Nirvanix
* If you are defining a provider that is custom to your requirements, such as for measuring your origin server, specify `0` as the value of `archetypeId`. This setting will result in a value of `CUSTOM` in the `archetype` property.
* If `fusionConfig.enabled` is `true` you must provide `fusionConfig.fusionProviderAcount` info
* If `pulseConfig.enabled` is `true` you must provide at least one of the `loadUrl` or `liveUrl`

### Example request in Python

```python
provider = {
        'archetypeId':               0,
        'displayName':               "Web Service Provider",
        'nickName':                  'ws_created',
        'radarConfig.enabled':       True,
        'radarConfig.usePublicData': False,
        'radarConfig.rttUrl'       : 'http://www.origin.com/cdx10b.js',
        'radarConfig.primeUrl'     : 'http://www.origin.com/cdx10b.js',
        'pulseConfig.enabled':       True,
        'pulseConfig.liveUrl':       'http://www.origin.com/live.html',
        'pulseConfig.liveRateSeconds': 300,
        'fusionConfig.enabled':      False,
}

body = urllib.urlencode(provider, True)
```

This request translates into a request body of:

```
fusionConfig.enabled=False&radarConfig.enabled=True&archetypeId=0&pulseConfig.liveUrl=http%3A%2F%2Fwww.origin.com%2Flive.html&pulseConfig.enabled=True&radarConfig.primeUrl=http%3A%2F%2Fwww.origin.com%2Fcdx10b.js&pulseConfig.liveRateSeconds=300&radarConfig.rttUrl=http%3A%2F%2Fwww.origin.com%2Fcdx10b.js&displayName=Web+Service+Provider&radarConfig.usePublicData=False&nickName=ws_created
```

This request body is then POSTed to the URL. The resulting response is:

```json
{
    "method": "post",
    "provider": {
        "archetype": "CUSTOM",
        "archetypeId": 0,
        "created": 1290286100550,
        "displayName": "Web Service Provider",
        "fusionConfig": {
            "enabled": false,
            "fusionProviderAccount": null
        },
        "id": "768",
        "modified": 1290286100550,
        "nickName": "ws_created",
        "owner": 10000,
        "pulseConfig": {
            "enabled": true,
            "liveRateSeconds": 300,
            "liveUrl": "http://www.origin.com/live.html",
            "loadRateSeconds": 60,
            "loadUrl": null
        },
        "radarConfig": {
            "customSecureUrl": null,
            "customUrl": null,
            "enabled": true,
            "primeSecureUrl": null,
            "primeUrl": "http://www.origin.com/cdx10b.js",
            "rttSecureUrl": null,
            "rttUrl": "http://www.origin.com/cdx10b.js",
            "usePublicData": false,
            "weight": 10,
            "xlSecureUrl": null,
            "xlUrl": null
        }
    },
    "success": true,
    "wsVersion": "0.1"
}
```

## <a id="load"></a>Load - /provider/768.json (GET)

### Arguments

None

## Example Response 

```json
{
    "method": "get",
    "provider": {
        "archetype": "CUSTOM",
        "archetypeId": 0,
        "created": 1290286100550,
        "displayName": "Web Service Provider",
        "fusionConfig": {
            "enabled": false,
            "fusionProviderAccount": null
        },
        "id": "768",
        "modified": 1290286100550,
        "nickName": "ws_created",
        "owner": 10000,
        "pulseConfig": {
            "enabled": true,
            "liveRateSeconds": 300,
            "liveUrl": "http://www.origin.com/live.html",
            "loadRateSeconds": 60,
            "loadUrl": null
        },
        "radarConfig": {
            "customSecureUrl": null,
            "customUrl": null,
            "enabled": true,
            "primeSecureUrl": null,
            "primeUrl": "http://www.origin.com/cdx10b.js",
            "rttSecureUrl": null,
            "rttUrl": "http://www.origin.com/cdx10b.js",
            "usePublicData": false,
            "weight": 10,
            "xlSecureUrl": null,
            "xlUrl": null
        }
    },
    "success": true,
    "wsVersion": "0.1"
}
```

## <a id="update"></a>Update - /provider/768.json (PUT)

### Arguments

These are the same as for provider creation.  However, it is not possible to modify the `archetypeId` or any of the read-only properties.

### Response

This is the same as for creation.

## <a id="delete"></a>Delete - /provider/768.json (DELETE)

### Arguments

None

### Example Response

```json
{
    "id": 768,
    "method": "delete",
    "success": true,
    "wsVersion": "0.1"
}
```