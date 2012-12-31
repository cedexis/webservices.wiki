The Live Docs are an interactive way to learn about and use the Cedexis API.  The Live Docs run in a browser window and are accessible by logging into the Cedexis Portal.  Use the Live Docs to get the details regarding what parameters an endpoint requires and the format of the data that the endpoint returns.

## Important Note
The Live Docs currently operate against your **production data**.  We currently don't provide a dev/stg environment to test your API client code.  This means you must **be careful** when developing and testing your API client code because you will be operating on **live production data**.

## Steps
1. [Open the Live Docs](#open)
1. [Explore](#explore)
1. [Next Steps](#nextsteps)

<a name="open"></a>
# Open the Live Docs
1. Log into the [Cedexis Portal](https://portal.cedexis.com/)
1. Navigate to *Admin -> Cedexis API (beta) -> [Live Docs](https://portal.cedexis.com/publicapiui/entry.html)*
   * Note: if you don't see the *Cedexis API (beta)* link please [contact us](01_gettingstarted#requestaccess) to request access

<a name="explore"></a>
# Explore
When you open the Live Docs page, you'll see a list titled **API Endpoints**.  These are the endpoints that were discussed in [[Accessing Dimension Data|v2 Accessing Dimension Data]] and [[Accessing Fact Data|v2 Accessing Fact Data]].  

Clicking on a specific endpoint will show you:

* The relative and absolute endpoint URI
* Any required parameters along with descriptions
* The response structure

You can actually execute the endpoints by clicking the *Try it out!* button on any endpoint.  

**Please remember that you are interacting with production data.**

Here's an example of clicking the *Try it out!* button on the probe types endpoint:

- - -

![Live Docs example](05_livedocs.png)

- - -

<a name="nextsteps"></a>
# Next Steps
Now that you have an overview of the Cedexis API, you'll probably want to start writing some code to use it.  See the [[Next Steps|v2 Next Steps]] to learn where to go from here.