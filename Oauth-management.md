## Overview

For an overview of using OAuth with Cedexis web services, see [[Authentication and authorization]].

* [Two-legged OAuth details](#two_legged_details)
* [OAuth provider tokens](#tokens)
* [OAuth provider token secret](#token_secret)
* [OAuth provider token delete](#token_delete)
* [OAuth consumer details](#consumer_details)
* [OAuth consumer details secret](#consumer_details_secret)
* [OAuth consumer details delete](#consumer_details_delete)

## <a id="two_legged_details"></a>Two-legged OAuth details - /super/oauth/\<zoneId\>/\<customerId\>.json (GET)

Returns the two-legged OAuth details for a customer.

**Note:** you must be approved by Cedexis to have access to this request.

### Arguments

* **zoneId** - in URL - the id of the zone the customer is a member of
* **customerId** - in URL - the id of the customer the two-legged OAuth details are required of 

## <a id="tokens"></a>OAuth provider tokens - /oauth/provider.json (GET)

Returns the list of provider tokens.

### Arguments

None

### Example response

```json
{
    "provider": [ 
        {
            "accessToken": true, 
            "callbackUrl": null, 
            "consumerKey": "db181df4-jkjk-4f24-8d2b-875ac3499b82", 
            "created": 1305150100027, 
            "id": "1742", 
            "modified": 1305150100027, 
            "value": "ab19410e-jkjk-4022-966c-111b3826d397", 
            "verifier": null
        },
	...
    ], 
    "success": true
}
```

## <a id="token_secret"></a>OAuth provider token secret - /oauth/provider/1742.json (GET)

Returns the secret for a given token ID.

### Arguments

* **Id** - in URL - the ID of the secret

### Example response

```json
{
    "id": 1742, 
    "secret": "abc-123", 
    "success": true
}
```

## <a id="token_delete"></a>OAuth provider token delete - /oauth/provider/1742.json (DELETE)

Deletes the given OAuth token.

### Arguments

* **Id** - in URL - the ID of the token to delete.

### Example response

```json
{
    "success": true
}
```

## <a id="consumer_details"></a>OAuth consumer details - /oauth/consumer.json (GET)

Returns the list of consumer details.

### Arguments

None

### Example response

```json
{
    "consumer": [
        {
            "consumerKey": "db181df4-jkjk-4f24-8d2b-875ac3499b82", 
            "consumerName": "J Random Script", 
            "created": 1302821889479, 
            "customerName": "J Random Company", 
            "defaultUrl": null, 
            "developerId": 1013, 
            "developerZoneId": 1, 
            "id": "256", 
            "modified": 1304546227187, 
            "resourceDescription": "Cedexis, Inc web services API", 
            "resourceName": "Cedexis API"
        }, 
        ...
    ], 
    "success": true
}
```

## <a id="consumer_details_secret"></a>OAuth consumer details secret - /oauth/consumer/256.json (GET)

Returns the consumer details secret for the given consumer ID.

### Arguments

* **Id** - in URL - the ID of the consumer to get the secret for.

### Example response

```json
{
    "id": 256, 
    "secret": "abc-123", 
    "success": true
}
```

## <a id="consumer_details_delete"></a>OAuth consumer details delete - /oauth/consumer/256.json (DELETE)

Deletes the consumer details for the given consumer ID.

### Arguments

* **Id** - in URL - the ID of the consumer details to delete

### Example response

```json
{
    "success": true
}
```