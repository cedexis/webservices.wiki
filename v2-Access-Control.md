Access to the Cedexis API is controlled using the OAuth 2.0 protocol.

The Cedexis API supports OAuth 2.0's [Client Credentials Flow](http://tools.ietf.org/html/draft-ietf-oauth-v2-31#section-1.3.4) for authorization.  Using the Client Credentials Flow, you'll first manually create an API client in the Cedexis Portal, then you'll use the client's id and secret to request an access token, and finally you'll pass the access token along with all of your API requests.

*Note: The following examples are presented in [curl](http://curl.haxx.se/).  Feel free to adapt these examples to your favorite programming language.*

## Steps
1. [Sign Up](#signup)
1. [Create an API Client](#create)
1. [Request an Access Token](#request)
1. [Access the API](#access)
1. [Next Steps](#nextsteps)

<a name="signup"></a>
# Sign Up
If you haven't done so already, you'll need to sign up for a [Cedexis account](https://portal.cedexis.com/public/signup.html) to get access to the API.  

<a name="create"></a>
# Create an API Client
Creating an API client allows to you access the Cedexis API.  You'll create the client by logging into the Cedexis Portal and creating a client by providing a `client_id`.  Your client will be created, along with a `client_secret` that only you know.  You'll use those values later when requesting an access token from the API.

1. Log into the [Cedexis Portal](https://portal.cedexis.com/)
1. Navigate to *Admin -> Cedexis API (beta) -> [OAuth 2.0 configuration](https://portal.cedexis.com/oauth2/entry.html)*
   * Note: if you don't see the *Cedexis API (beta)* link please [[contact us|v2 Getting Started#wiki-requestaccess]] to request access
1. Add a new OAuth client by entering a short but descriptive client id in the `client_id` field and clicking *Add New Client*.
1. When your new client is created, make note of both the `client_id` and `client_secret` as these are the credentials you'll use to access the API

*Note: your `client_secret` is essentially a password - because it is precious, keep it secret, keep it safe.*

<a name="request"></a>
# Request an Access Token
Now that you've got a `client_id` and `client_secret`, you can request an `access_token`.  An `access_token` is essentially a long-lived token that will allow your client to call API methods.  Access tokens issued by the API are long lived, so just request one and save it to use for future API calls.  Once you get an `access_token`, you will include it in all future API requests.


##### Request an `access_token`
Use your `client_id` and `client_secret`:

```
curl https://portal.cedexis.com/api/oauth/token \
   -d 'client_id=YOUR_CLIENT_ID' \
   -d 'client_secret=YOUR_CLIENT_SECRET' \
   -d 'grant_type=client_credentials'
```

##### Save the `access_token`
You should receive a JSON response similar to the following:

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

Make special note of the `value` field - it contains the `access_token` (you can ignore the rest of the response).  In the response above, the `access_token` is `6c0d7e8e-2ed8-4827-bd4f-5d5077fd8866`.

<a name="access"></a>
# Access the API
You can use the `access_token` to make API requests:

```
curl https://portal.cedexis.com/api/v2/system.json/ping \
   -H 'Authorization: Bearer YOUR_ACCESS_TOKEN'
```

You should see a response containing the current server time:

```json
{
  "datetime": "Fri Dec 28 15:22:58 UTC 2012"
}
```

Here are a few other endpoints that you can quickly try out:

* `https://portal.cedexis.com/api/v2/applications.json`
* `https://portal.cedexis.com/api/v2/providers.json`
* `https://portal.cedexis.com/api/v2/subcontinents.json`

<a name="nextsteps"></a>
# Next Steps
Now that you've successfully authenticated with the API, you can proceed to [[Accessing Dimension Data|v2 Accessing Dimension Data]] to learn how to access data like platforms, applications, etc.