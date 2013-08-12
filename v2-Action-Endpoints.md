Fusion Purge and other actions are performed through the actions endpoints.

## Base URL
The base URL for the actions endpoints is:

### `https://portal.cedexis.com/api/v2/actions`

## Live Docs
Full method level documentation for the actions endpoints can be found in the Live Docs.

### [Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=actions)

## Fusion Purge
The Cedexis API allows you to send purge requests programmatically so that you can script your purges. In order to use the API you will need to setup your Fusion Services in the [Portal](https://portal.cedexis.com/fusion/services.html) and have attached them in [Global Purge](https://portal.cedexis.com/fusion/purge.html).

The following actions are available for Fusion Purge:

* [Invoke a purge](#invoke_a_purge)
* [Get the log of recent purges](#purges_log)
* [Query the status of a purge](#purge_status)


<a name="invoke_a_purge"></a>
### Invoke a purge

```
curl -H 'Authorization: Bearer <token>' -H \
	'Content-type: application/json' \
	-X POST \
	-d '{"uris":["/my_file.js"]}' \
	https://portal.cedexis.com/api/v2/actions/fusion/purge.json
```
```json
{
  "status" : "in_progress",
  "platforms" : [
    2049,
    2047
  ],
  "id" : 1037,
  "purgeDate" : 1360865547177,
  "name" : "/my_file.js",
  "purgedUris" : [
    "/my_file.js"
  ]
}
```

If you only wish to purge one CDN, you can indicate it in the variable `platformIds`:

```
curl -H 'Authorization: Bearer <token>' \
	-H 'Content-type: application/json' \
	-X POST \
	-d '{"uris":["/my_file.js"],"platformIds":[2047]}' \
	https://portal.cedexis.com/api/v2/actions/fusion/purge.json
```
```json
{
  "status" : "in_progress",
  "platforms" : [
    2047
  ],
  "id" : 1038,
  "purgeDate" : 1360865547177,
  "name" : "/my_file.js",
  "purgedUris" : [
    "/my_file.js"
  ]
}
```

<a name="purges_log"></a>
### Get the log of recent purges

```
curl -H 'Authorization: Bearer <token>' \
	https://portal.cedexis.com/api/v2/actions/fusion/purge.json
```
```json
[
  {
    "status" : "completed",
    "platforms" : [
      2047
    ],
    "id" : 1038,
    "purgeDate" : 1360865547177,
    "name" : "/my_file.js",
    "purgedUris" : [
      "/my_file.js"
    ]
  },
  {
    "status" : "completed",
    "platforms" : [
      2047,
      2049
    ],
    "id" : 1037,
    "purgeDate" : 1360865490126,
    "name" : "/my_file.js",
    "purgedUris" : [
      "/my_file.js"
    ]
  }
]
```

<a name="purge_status"></a>
### Query the status of a purge

```
curl -H 'Authorization: Bearer <token>' \
	https://portal.cedexis.com/api/v2/actions/fusion/purge.json/1038
```
```json
{
  "status" : "in_progress",
  "platforms" : [
    2049,
    2047
  ],
  "id" : 1038,
  "purgeDate" : 1360865547177,
  "name" : "/my_file.js",
  "purgedUris" : [
    "/my_file.js"
  ]
}
```