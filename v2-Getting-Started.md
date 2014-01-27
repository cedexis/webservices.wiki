Thank you for participating in the pre-release of version 2.0 of the Cedexis web services API. We're eager for your feedback on the new API. Please send your comments and questions to [support@cedexis.com](mailto:support@cedexis.com).

# Overview

There are a couple of steps to getting started with the API.

1. Set up authentication
2. Explore the API with the interactive documentation

# Set up authentication

## Configure an OAuth 2.0 API client

1. Log into the [Cedexis portal](https://portal.cedexis.com/)
2. Navigate to *Admin -> Cedexis API (beta) -> [OAuth 2.0 configuration](https://portal.cedexis.com/oauth2/entry.html)*
3. Add a new OAuth client by entering a short but descriptive client id in the `client_id` field and clicking `Add New Client`.
4. When your new client is created, make note of both the `client_id` and `client_secret` as these are the credentials you'll use to access the API.
 
## Authenticate using OAuth
 
Note: the following examples use `curl` from the command line to make API requests.

You've got a `client_id` and `client_secret`.  The final pieces of the OAuth API jigsaw puzzle are to: 
 
1. Request an `access_token` using your `client_id` and `client_secret`
```
curl -d 'client_id=YOUR_CLIENT_ID' \
     -d 'client_secret=YOUR_CLIENT_SECRET' \
     -d 'grant_type=client_credentials' \
     https://api.cedexis.com/api/oauth/token
```

2. Assuming the stars are in alignment, you'll get back a small JSON encoded response that contains your `access_token`:
```json
{
    "access_token": "6c0d7e8e-2ed8-4827-bd4f-5d5077fd8866",
    "token_type": "bearer",
    "expires_in": 0,
    "value": "6c0d7e8e-2ed8-4827-bd4f-5d5077fd8866",
    "expiration": null,
    "tokenType": "bearer",
    "refreshToken": null,
    "scope": [],
    "additionalInformation": {},
    "expired": false,
    "expiresIn": 0
}
```

    You'll use this access token to make your API requests in the next step.
3. This is it.  The moment you've been waiting for.  Making an API request.
```
curl https://api.cedexis.com/api/v2/reporting/applications/dns.json \ 
    -H 'Authorization: Bearer YOUR_ACCESS_TOKEN'
```

    You should see a response containing a list of Openmix applications from your account:
```json
[  
    {  
        "id": 10,   
        "name": "static routing",
        "description": "simple static routing"  
    },   
    {  
        "id": 11,   
        "name": "rtt",
        "description": "simple RTT app"  
    },   
    {  
        "id": 12,   
        "name": "rr",
        "description": "simple round robin app"  
    }  
]
```

You did it! 
 
# Interactive docs
 
1. Log into the [Cedexis portal](https://portal.cedexis.com/)
2. Navigate to `Admin -> [Cedexis API (beta)](https://portal.cedexis.com/apiresources.html)`
3. Click on of the links in the Live Docs section to explore the API.
 
You can use this list of endpoints to access the API from the command line.  For example, one of the endpoints listed is `/platforms`.  So why not try a command line API call to that endpoint?
```
curl https://api.cedexis.com/api/v2/reporting/platforms.json \
    -H 'Authorization: Bearer YOUR_ACCESS_TOKEN'  
```

Response:
```json
[{
    "id": 4392,
    "name": "Amazon EC2 - Asia NE (Tokyo) 1A",
    "aliasedCommunityPlatformId": 291,
    "aliasedCommunityPlatformName": "Amazon EC2 - Asia NE (Tokyo) 1A"
}, {
    "id": 2817,
    "name": "Akamai",
    "aliasedCommunityPlatformId": 85,
    "aliasedCommunityPlatformName": "Akamai"
}] 
```