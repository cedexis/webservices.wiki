Fusion Purge and other actions are performed through the actions endpoints.

## Base URL
The base URL for the actions endpoints is:

### `https://api.cedexis.com/api/v2/actions`

## Live Docs
Full method level documentation for the actions endpoints can be found in the Live Docs.

### [Live Docs](https://portal.cedexis.com/publicapiui/entry.html?areaPath=actions)

## Fusion Purge
The Cedexis API allows you to send purge requests programmatically so that you can script your purges. In order to use the API you will need to setup your Fusion Services in the [Portal](https://portal.cedexis.com/fusion/services.html) and have attached them in [Global Purge](https://portal.cedexis.com/fusion/purge.html).

The following actions are available for Fusion Purge:

* [List purge-able Fusion platforms](#list_platforms)
* [Invoke a purge](#invoke_a_purge)
* [Get the log of recent purges](#purges_log)

<a name="list_platforms"></a>
### List purge-able Fusion platforms

```
curl -H 'Authorization: Bearer <token>' \
	https://api.cedexis.com/api/v2/actions/fusion/purge.json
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

<a name="invoke_a_purge"></a>
### Invoke a purge

```
curl -H 'Authorization: Bearer <token>' -H \
	'Content-type: application/json' \
	-X POST \
	-d '{"uris":["/my_file.js"]}' \
	https://api.cedexis.com/api/v2/actions/fusion/purge.json
```
```json
{
  "status": "accepted"
}
```

If you only wish to purge one CDN, you can indicate it in the variable `platformIds`:

```
curl -H 'Authorization: Bearer <token>' \
	-H 'Content-type: application/json' \
	-X POST \
	-d '{"uris":["/my_file.js"],"platformIds":["11c64b","55c63e"]}' \
	https://api.cedexis.com/api/v2/actions/fusion/purge.json
```
```json
{
  "status": "accepted"
}
```

<a name="purges_log"></a>
### Get the log of recent purges

```
curl -H 'Authorization: Bearer <token>' \
	https://api.cedexis.com/api/v2/actions/fusion/purge.json
```
```json
{
  "1391851230416": {
    "connector_id": "07a893",
    "uris": "/test/*",
    "details": {
      "1391851230416": "[CDNetworks www.example.com purge complete",
      "1391851229202": "[CDNetworks www.example.com init: /test/*, pad: www.example.com",
      "1391851230377": "[CDNetworks www.example.com result: [paths:[/test/*], details:wildcard rest flush (1 items), resultCode:200, pid:310546182, notice:]"
    },
    "status": "completed",
    "service": "CDNetworks",
    "user_email": "api_call",
    "identifier": "www.example.com"
  }
}
```

## Fusion Purge ACLs

Fusion allows administrators to limit users ability to purge hostnames. Each user can be assigned multiple hostnames that he or she is allowed purge.

The following actions are available for Fusion Purge ACLs:

* [List Purge ACLs](#list_acls)
* [Create a new Purge ACL](#create_acl)
* [Output a Purge ACL](#get_acl)
* [Update a Purge ACL](#update_acl)
* [Delete a Purge ACL](#delete_acl)

<a name="list_acls"></a>
### List Purge ACLs

```
curl -H 'Authorization: Bearer <token>' \
	https://api.cedexis.com/api/v2/actions/fusion/purge.json/acl
```
```json
[{
  "id":6,
  "email":"me@yahoo.com",
  "hosts":["www.portal.com"]
}]
```

<a name="create_acl"></a>
### Create a new Purge ACL

```
curl -H 'Authorization: Bearer <token>' -H \
	'Content-type: application/json' \
	-X POST \
	-d '{"hosts":["www.home.com"], "email":"me@yahoo.com"}' \
	https://api.cedexis.com/api/v2/actions/fusion/purge.json/acl
```
```json
{
  "id":6,
  "email":"me@yahoo.com",
  "hosts":["www.portal.com"]
}
```

<a name="get_acl"></a>
### Output a Purge ACL

```
curl -H 'Authorization: Bearer <token>' \
	https://api.cedexis.com/api/v2/actions/fusion/purge.json/acl/6
```
```json
{
  "id":6,
  "email":"me@yahoo.com",
  "hosts":["www.portal.com"]
}
```

<a name="update_acl"></a>
### Update a Purge ACL

```
curl -H 'Authorization: Bearer <token>' -H \
	'Content-type: application/json' \
	-X PUT \
	-d '{"hosts":["www.home.com"], "email":"me@yahoo.com"}' \
	https://api.cedexis.com/api/v2/actions/fusion/purge.json/acl/6
```
```json
{
  "id":6,
  "email":"me@yahoo.com",
  "hosts":["www.home.com"]
}
```

<a name="delete_acl"></a>
### Delete a Purge ACL

```
curl -H 'Authorization: Bearer <token>' -H \
	'Content-type: application/json' \
	-X DELETE \
	https://api.cedexis.com/api/v2/actions/fusion/purge.json/acl/7
```
```json
```