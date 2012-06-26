## Overview

* [Create and update method and encoding note](#encoding)
* [List applications](#list)
* [Create an application](#create)
* [Load an application](#load)
* [Update an application](#update)
* [Delete an application](#delete)

## <a id="encoding"></a>Create and update method and encoding note

The PHP code that defines an application has the potential to be quite long so creation and update of application entities must utilize `multipart-mime` encoding of the request body instead of `application-x-www-form-urlencoded`.  However, the Cedexis web service cannot accept `multipart-mime` encoded requests when the request method is PUT, so instead of PUTting to `/application/<id>.json`, you must POST to it instead. In this instance you should NOT use the `_method=PUT` workaround since the server will interpret that as a PUT, but it is expecting POST when updating applications.

## <a id="list"></a>List - /application.json (GET)

### Arguments

None

### Example response

```json
{
    "apps": [
        {
            "appVersion": 2,
            "created": 1290026090142,
            "data": "<?php\nfunction process_request($Cedexis) {\n    return \"r
adar.cedexis.com,cotendo\";\n}\n?>",
            "defaultCname": "ws.cname",
            "description": "uploaded via web service",
            "displayName": "web services test",
            "id": "17",
            "modified": 1290026090258,
            "owner": 10000
        },
    ],
    "method": "get",
    "success": true,
    "wsVersion": "0.1"
}
```

## <a id="create"></a>Create - /application.json (POST multipart-mime encoded body)

### Arguments

* **displayName** - the display name of the application
* **description** - the description of the application
* **defaultCname** - (optional) the default CNAME for the application. Also called the Fallback CNAME.
* **data** - the contents of the PHP script

### Example response

```json
{
    "app": {
        "appVersion": 2,
        "created": 1290286743983,
        "data": "<?php\nfunction process_request($Cedexis) {\n    return \"radar.cedexis.com,cotendo\";\n}\n?>",
        "defaultCname": "ws.cname",
        "description": "uploaded via web service",
        "displayName": "web services test",
        "id": "31",
        "modified": 1290286743983,
        "owner": 10000
    },
    "method": "post",
    "success": true,
    "wsVersion": "0.1"
}
```

## <a id="load"></a>Load - /application/31.json (GET)

### Arguments

None

### Response

{
    "app": {
        "appVersion": 2,
        "created": 1290026090142,
        "data": "<?php\nfunction process_request($Cedexis) {\n    return \"radar
.cedexis.com,cotendo\";\n}\n?>",
        "defaultCname": "ws.cname",
        "description": "uploaded via web service",
        "displayName": "web services test",
        "id": "31",
        "modified": 1290026090258,
        "owner": 10000
    },
    "method": "get",
    "success": true,
    "wsVersion": "0.1"
}

## <a id="update"></a>Update - /application/31.json (POST multipart-mime encoded body)

### Arguments

These arguments are the same as for [create](#create).

### Example response

The example response is the same as for [create](#create).

## <a id="delete"></a>Delete - /application/31.json (DELETE)

### Arguments

None

### Example response

```json
{
    "id": 31,
    "method": "delete",
    "success": true,
    "wsVersion": "0.1"
}
```