# General Steps

This short guide will walk you through creating an OAuth2 API Client, using that client to request an OAuth2 access token, and using that token along with `curl` on the command line to make API requests.

1. In a web browser, [Log in](http://portal.cedexis.com) to the Cedexis Portal
1. Navigate to the [OAuth2 configuration page](http://portal.cedexis.com/oauth2/entry.html)
1. Add an API Client (choose an easy to remember client_id)
1. Now from the command line with `curl` (or `wget` or a similar utility), request an OAuth2 access token:
```
curl -d 'client_id=<your_client_id>' -d 'client_secret=<your_client_secret>' \
     -d 'grant_type=client_credentials' \
     https://portal.cedexis.com/publicapi/oauth/token"
```
1. You'll receive a response like this:
```json
{
    "access_token" : "<access_token_value>",
    "token_type" : "bearer"
}
```
1. Take the `access_token` value from the response and add it as an HTTP Authorization header to make an API request:
```
    curl -H 'Authorization: Bearer <access_token_value>' https://portal.cedexis.com/publicapi/v1/system/ping
    curl -H 'Authorization: Bearer <access_token_value>' https://portal.cedexis.com/publicapi/v1/applications.json
    curl -H 'Authorization: Bearer <access_token_value>' https://portal.cedexis.com/publicapi/v1/platforms.json
    curl -H 'Authorization: Bearer <access_token_value>' https://portal.cedexis.com/publicapi/v1/countries.json
```

# What to Try Next

Now that you've successfully used the Public API from the command line, you'll probably want to try from your favorite programming language next.  


* TODO: point to live docs
* TODO: point to example client code
* TODO: list overview of all endpoints (what each endpoint is)