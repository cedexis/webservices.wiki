# Authentication and Authorization

The web services use [OAuth 1.0a](http://tools.ietf.org/html/rfc5849) for all authentication and authorization. OAuth 1.0a is a 3-legged authentication mechanism which requires a registered user on the Cedexis system to validate API access, but allows continued access without human interaction once that validation has occurred.

**Note:** the following URLs in this document are relative to https://portal.cedexis.com/cedexis_ws/ unless otherwise noted.

## Terminology

* **Consumer** - An application which will access the Cedexis web service API
* **Provider** - The Cedexis web service
* **User** - user with authentication credentials on the Cedexis portal
* **ConsumerKey** - A unique identification string assigned to a single `Consumer` application
* **ConsumerSecret** - A secret string, shared between `Consumer` and `Provider`, and used to sign all web service requests in order to prove identity
* **ConsumerDetails** - a reference to both the `ConsumerKey` and `ConsumerSecret`
* **Token** - an id and secret pair, issued by the web service to identify a particular user.  Requests on behalf of a user are signed with both the shared `ConsumerSecret` and a `TokenSecret` in order to uniquely identify both the `Consumer` app and the user on behalf of whom the app is accessing the service.
* **RequestToken** - A token that is not yet associated with a user, issued to a `Consumer` so that it may request a user for authorization to the Cedexis `Provider`.
* **AccessToken** - A token that has been associated with a particular user and authorized by that user with a set of permissions which can be used to access the Cedexis `Provider` on behalf of the user.  
* **Signature** - Both the integrity and authenticity of a request must be verifiable by the `Consumer`.  This is accomplished by creating a string that is unique to a request, consisting of request method, path, query string params, a timestamp, and a one-time-use arbitrary value (which prevents someone from simply re-issuing an already-signed request). That string is then hashed in combination with a shared secret and the signature is sent with the request. When the request is received, the `Provider` can reconstruct the string that should have been hashed, hash it using the same share secret, and determine that the provided signature matches the computed signature in order to ensure that the request has not been modified and that it was sent by someone in possession of the `ConsumerSecret`.

## OAuth Sample Code

The oauth module provided in the Cedexis web service sample code is based on the `oauth2` module available from https://github.com/simplegeo/python-oauth2 but that codebase was sufficiently bug-ridden that it is necessary to distribute a modified version of the module until our fixes are committed to the codebase.  The sample code is distributed with the modified module.  If you run the samples from within that directory, the module will be found automatically.  If you wish to install the module into your local Python installation, just run 'python setup.py install' - which may require superuser privileges to complete, in which case you should run via sudo.

There is a script called `access_token.py` which will go through the steps necessary to generate a valid access token when supplied with a hostname, `ConsumerKey`, and `ConsumerSecret`, like so:

```
./access_token.py  portal.cedexis.com  this-is-a-consumer-key  this-is-a-consumer-secret
```

Each of the other scripts in the sample distribution require hostname, `ConsumerKey`, `ConsumerSecret`, access token key, and access token secret, like so:

```
./provider_tests.py  portal.cedexis.com  this-is-a-consumer-key  this-is-a-consumer-secret  access-token-key  access-token-secret
```

There are examples of every available API call in the various sample scripts.

## The Authentication Process

Before a `Consumer` can access the web service, a `ConsumerDetails` string must be issued which identifies an application. You can access the API page in the Cedexis portal in order to generate a `ConsumerKey` and `ConsumerSecret` pair.  Anyone in possession of the `ConsumerSecret` can pose as your app, so be sure to keep it secure.  Once you are in possession of a `ConsumerKey` and `ConsumerSecret` the rest of the authentication process will be driven by your `Consumer` app.

**Note:** while the OAuth authentication process appears complicated, it is automated by OAuth client libraries available for every widely used language.  Configuration of such libraries usually consists only of providing the `ConsumerKey` and `ConsumerSecret`, as well providing base URLs for fetching a `RequestToken` and an `AccessToken`, which are as follows for the Cedexis web service API:

```
/oauth/request_token
/oauth/access_token
```

First, a brief description of the OAuth authentication process.

1. Ask the web service for a `RequestToken` to be associated with this `Consumer`
2. Ask a user to authorize the `RequestToken` by logging into Cedexis and granting authorization, returning a PIN verifier
3. Ask the web service for an `AccessToken` by submitting the PIN verifier along with a signature constructed with both `ConsumerSecret` and `RequestToken` secret
4. Sign all subsequent API requests with both `ConsumerSecret` and `RequestToken` secret

### But what does all that mean?

The first leg of OAuth authentication is for the API `Consumer` to retrieve a `RequestToken` from the web service. The OAuth 1.0a specification requires that an `oauth_callback` be provided with the initial `RequestToken` request.  After a user has approved the `Consumer` to access the `Provider` on their behalf at the Cedexis portal it is possible for the portal to automatically redirect the user back to the 3rd party application. This assumes that the `Consumer` is also a browser-based application which is not a requirement of the Cedexis API.  OAuth 1.0a mandates that if no automatic redirection is possible, the `Consumer` must provide the string 'oob' (out of band) as the `oauth_callback` parameter in the `RequestToken` request.  That string will be treated specially by the portal.

An example request, using the GET HTTP request method, would look like this:

```
/oauth/request_token?oauth_nonce=34117174&oauth_timestamp=1290201084&oauth_consumer_key=deab41f9-dffc-4341-9ef5-6242774af546&oauth_signature_method=HMAC-SHA1&oauth_version=1.0&oauth_signature=rcPy0XVrlp41O%2FzzmomHajHjM1k%3D&oauth_callback=oob
```

The details of how to structure and sign an OAuth request is beyond the scope of this documentation.  There are OAuth clients available in every commonly used programming language which will do the work.  In most cases, you would only need to provide the URL for a request token and the `ConsumerKey` and `ConsumerSecret` and the client will furnish the other values and sign the request.

The response to such a request will look something like this:

```
oauth_token=72abfe3-3879-45ef-0023-aed5436fg6721&oauth_token_secret=9frIdL5%2F&oauth_callback_confirmed=true
```

The `oauth_token` is the token's identifier. `oauth_token_secret` is the shared secret. The names and values are URL encoded and must be decoded before use.  Your OAuth client will know how to extract the id and secret from the response.

It is now necessary for a user on the Cedexis system to authorize the `Consumer` via this `RequestToken`.  This is the "2nd leg" of OAuth's 3-legged authentication mechanism.  The user authorizes `Consumer` access by logging into the portal and manually verifying `Consumer` access after which they will be redirected back to the callback, if appropriate.  Your application should ask them to log into the Cedexis portal and authorize your app on the API page. 

Once the token is authorized, a PIN code called an `oauth_verifier` is generated and associated with the request.  The `Consumer` will eventually be able to exchange the `RequestToken` and the `oauth_verifier` for a fully authorized `AccessToken`.  If the portal issues a callback redirect, it will include the `oauth_verifier` in the query string of the redirect, as well as the `RequestToken` id to which it is associated:

```
http://my.callback.url/authorized?oauth_token=72abfe3-3879-45ef-0023-aed5436fg6721&oauth_verifier=HAZLJ8
```

If the callback is out-of-band then the user must manually provide the `oauth_verifier` to the `Consumer`, usually by typing it into the user interface.

The `Consumer` can now exchange the `RequestToken` and verifier for the third leg of OAuth's 3-legged authentication mechanism - the `AccessToken`.  The `AccessToken` is a fully authorized token which can be used to access the web service `Provider` with no further human intervention on any requests. This exchange is very similar to the `RequestToken` request except that the signature is constructed with both the `ConsumerSecret` and the `AccessToken` secret and the `oauth_verifier` must be included in the request, which will look something like this:

```
/oauth/access_token?oauth_version=1.0&oauth_signature=6ntGpDaoo6zk%2BRx4pHU2xMoUos4%3D&oauth_token=72abfe3-3879-45ef-0023-aed5436fg6721&oauth_nonce=11567052&oauth_timestamp=1290202846&oauth_signature_method=HMAC-SHA1&oauth_consumer_key=deab41f9-dffc-4341-9ef5-6242774af546&oauth_verifier=HAZLJ8
```

**Note:** these requests can be issued via either GET with a query string or POST with a request body.

The `AccessToken` response is identical in structure to the `RequestToken` response, but without the `oauth_callback_confirm` parameter.  Once an `AccessToken` has been generated the `Request` token is invalidated and can no longer be used.  All subsequent requests to the `Provider` must be signed with the `ConsumerSecret` and the `AccessToken` secret.

If you wish to use oauth in an application which will not be run with human intervention you must authorize an `AccessToken`  and you can then hard code the `AccessToken` id and secret into your script.  While `AccessTokens` can remain valid for a very long time it is impossible to guarantee that they will be valid forever and your application should be prepared to fetch a new one if the old one is invalidated (or at least notify you that authentication is no longer succeeding). All failed authentication attempts will receive an HTTP 401 response.