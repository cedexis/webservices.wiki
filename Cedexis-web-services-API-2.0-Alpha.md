Thank you for participating in the pre-release of version 2.0 of the Cedexis web services API. We're eager for your feedback on the new API. Please send your comments and questions to [dev@cedexis.com](mailto:dev@cedexis.com).

You'll need to request access to this version of the web services API for the alpha.

# Overview

There are a couple of steps to getting started with these web services.

1. Set up authentication
2. Explore the API with the interactive documentation

# Set up authentication

## Configure an OAuth 2.0 API client

1. Log into the [Cedexis portal](https://portal.cedexis.com/)
2. Navigate to `Admin -> Cedexis API (beta) -> OAuth 2.0 configuration` (if you don't see the `Cedexis API (beta)` link please contact us for access)
3. Add a new OAuth client by entering a short but descriptive client id in the `client_id` field and clicking `Add New Client`.
4. When your new client is created, make note of both the `client_id` and `client_secret` as these are the credentials you'll use to access the API (don't worry, that part's coming soon!).
 
## Authenticate using OAuth
 
Note: the following examples use curl from the command line to make API requests.

You've got a `client_id` and `client_secret`.  The final pieces of the OAuth API jigsaw puzzle are to: 
 
1. Request an `access_token` using your `client_id` and `client_secret`
```
curl -d 'client_id=YOUR_CLIENT_ID' -d 'client_secret=YOUR_CLIENT_SECRET' -d 'grant_type=client_credentials' --insecure https://portal.cedexis.com/publicapi/oauth/token
```
2. Assuming the stars are in alignment, you'll get back a small JSON encoded response that contains your `access_token` (the `value` field):
```json
{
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
curl --insecure https://portal.cedexis.com/publicapi/v1/applications.json -H 'Authorization: Bearer YOUR_ACCESS_TOKEN'
```

    You should see a response containing a list of Openmix applications from your account:
```json
[  
    {  
        "id": 10,   
        "name": "static routing"  
    },   
    {  
        "id": 11,   
        "name": "rtt"  
    },   
    {  
        "id": 12,   
        "name": "rr"  
    }  
]
```

You did it! 

As mentioned previously, the API is currently in ALPHA testing and currently only exposes a small subset of the data we eventually plan to make available.  You may be wondering exactly what data it does expose, and the format of that data.  In that case, you'll want to play with the interactive API docs in the portal.
 
# Interactive docs
 
1. Log into the [Cedexis portal](https://portal.cedexis.com/)
2. Navigate to `Admin -> Cedexis API (beta) -> Live Docs`
3. Click on any of the links under API Endpoints and see what you see.
 
You can use this list of endpoints to access the API from the command line.  For example, the second endpoint listed is `/platforms`.  So why not try a command line API call to that endpoint?
```
curl --insecure https://portal.cedexis.com/publicapi/v1/platforms.json -H 'Authorization: Bearer YOUR_ACCESS_TOKEN'  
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
}
] 
```