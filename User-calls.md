## Overview

* [List users](#list)
* [Create a user](#create)
* [Load a user](#load)
* [Update a user](#update)
* [Delete a user](#delete)

## <a id="list"></a>List - /user.json (GET)

### Arguments

None

### Example response

```json
{
    "method": "get",
    "success": true,
    "users": [
        {
            "accountId": 10000,
            "created": 1259127126283,
            "email": "someone@somewhere.com",
            "id": "1",
            "lastLoginLocation": "127.0.0.1",
            "lastLoginTime": 1284476108708,
            "modified": 1289546976532
        },
    ],
    "wsVersion": "0.1"
}
```

## <a id="create"></a>Create - /user.json (POST)

### Arguments

* **email** - required and must be valid email address.  Password info will be emailed to this address.

### Example response

```json
{
    "method": "post",
    "success": true,
    "user": {
        "accountId": 10000,
        "created": 1290287726271,
        "email": "nobody@cedexis.com",
        "id": "560",
        "lastLoginLocation": null,
        "lastLoginTime": null,
        "modified": 1290287726271
    },
    "wsVersion": "0.1"
}
```

**Note:** it is not possible to retrieve a password via the web service.  Please use the password reset functionality on the Cedexis portal to modify a password.

## <a id="load"></a>Load - /user/560.json (GET)

### Arguments

None

### Example response

```json
{
    "method": "get",
    "success": true,
    "user": {
        "accountId": 10000,
        "created": 1262890816817,
        "email": "nobody@cedexis.com",
        "id": "560",
        "lastLoginLocation": "127.0.0.1",
        "lastLoginTime": 1274338511418,
        "modified": 1289546976532
    },
    "wsVersion": "0.1"
}
```

## <a id="delete"></a>Delete - /user/560.json (DELETE)

### Arguments

None

### Example response

```json
{
    "id": 560,
    "method": "delete",
    "success": true,
    "wsVersion": "0.1"
}
```