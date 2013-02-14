The Cedexis API allows you to send purge requests assuming you have already setup your Fusion Services in the [Portal](https://portal.cedexis.com/fusion/services.html) and have linked them to [Global Purge](https://portal.cedexis.com/fusion/purge.html).

The following functionalities are exposed via REST services:

* [List connected platforms](#list_connected_platforms)
* [Invoke a purge](#invoke_a_purge)
* [Query the status of a purge](#purge_status)
* [Get the log of recent purges](#purges_log)

<a name="list_connected_platforms"></a>
## List connected platforms

```
curl -H 'Authorization: Bearer <token>' \
	https://portal.cedexis.com/api/v2/fusion/purge.json/list
```
```json
[
  {
    "id" : 2049,
    "name" : "Level3"
  },
  {
    "id" : 2047,
    "name" : "Akamai"
  }
]
```

<a name="invoke_a_purge"></a>
## Invoke a purge

```
curl -H 'Authorization: Bearer <token>' -H \
	'Content-type: application/json' \
	-X POST \
	-d '{"uris":["/my_file.js"]}' \
	https://portal.cedexis.com/api/v2/fusion/purge.json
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
	https://portal.cedexis.com/api/v2/fusion/purge.json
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

<a name="purge_status"></a>
## Query the status of a purge

```
curl -H 'Authorization: Bearer <token>' \
	https://portal.cedexis.com/api/v2/fusion/purge.json/status/1038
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

<a name="purges_log"></a>
## Get the log of recent purges

```
curl -H 'Authorization: Bearer <token>' \
	https://portal.cedexis.com/api/v2/fusion/purge.json/log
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
