We provide a sample API client that you can use as an example to build your own API client.  The client includes a command line interface (see [Running the Client](#running)) and [the source code](#source).

## Steps
1. [Prerequisites](#prereqs)
1. [Running the Client](#running)
1. [Client Source Code](#source)

<a name="prereqs"></a>
# Prerequisites
* Set up OAuth 2.0 [[Access Control|v2 Access Control]]
* Install the latest Groovy ([alternate install](http://groovy.codehaus.org/Installing+Groovy)):
```
curl -s get.gvmtool.net | bash
...
gvm install groovy
...
groovy -version
Groovy Version: 2.1.2 JVM: 1.7.0_17 Vendor: Oracle Corporation OS: Mac OS X
```

<a name="running"></a>
# Running the Client
## Prerequisites
* Set up OAuth 2.0 [[Access Control|v2 Access Control]]

## Running
1. Clone this repository:
```
git clone git@github.com:cedexis/webservices.git
```
1. Build the client:
```
cd webservices/
./gradlew :samples:v2:apiclient:installApp
...
...
BUILD SUCCESSFUL
```
1. Run the client using your OAuth 2.0 credentials:
```
./samples/v2/apiclient/build/install/apiclient/bin/apiclient \
    --client_id <your_client_id> \
    --client_secret <your_client_secret>
```

### Sample Client Output
```
./samples/v2/apiclient/build/install/apiclient/bin/apiclient \
    --client_id <your_client_id> \
    --client_secret <your_client_secret>
```

```
uri: https://portal.cedexis.com/api, client_id: your_client_id, client_secret: 5fh4j9...
--------------------------------------------------
---------------Command - Choose One---------------
--------------------------------------------------
0 : Welcome
1 : Exit
2 : Ping and API Version Check
3 : List Applications
4 : List Continents
5 : List Subcontinents
6 : List Countries
7 : List Customers
8 : List Probe Types
9 : List User Agents
10 : List Statistics
11 : Search Providers
12 : Search Networks
13 : List Referrers
14 : Add Referrer
Enter Command #:
8
-------------------Executing...-------------------
List Probe Types...
[id:46, protocol:SSLMOBILE, name:Mobile SSL Page Load Response Time, measurement:NAVTIME]
[id:60, protocol:HTTP, name:HTTP Total Page Load, measurement:NAVTIME_PAGELOAD]
...
...
```

<a name="source"></a>
# Client Source Code
The sample client is written in [Groovy](http://groovy.codehaus.org/) and is built/run using [Gradle](http://www.gradle.org/).

## Source Code
First, cd into the `apiclient` project directory:
```
cd webservices/samples/v2/apiclient
```

* The most interesting code is located in:
** `src/main/groovy/com/cedexis/api/v2/sampleclient`
** `src/test/groovy/com/cedexis/api/v2/sampleclient`
