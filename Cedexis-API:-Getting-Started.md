# Getting Started
This getting started guide introduces you to the Cedexis API and walks through the steps required to access it.

The Cedexis API allows you to access your Cedexis data programmatically.  You can use the Cedexis API to add or edit new platforms, Openmix applications, and more.  Additionally, the API provides an easy way to access recent and historic traffic or decision data for your platforms and applications.  

There are two versions of the Cedexis API: 

* The **deprecated version**, which is available at `https://portal.cedexis.com/cedexis_ws`
* The **new version**, which is available at `https://portal.cedexis.com/api`

**This guide focuses solely on the new version of the API.**  The new version was rewritten from the ground up to be easier to set up and use.  It is currently limited to read only methods for accessing your Cedexis data.  We will be adding full C(reate) R(ead) U(pdate) D(elete) capabilities in the future. 

## Steps
1. [Sign up for a Cedexis Account](#signup)
1. [Request API Access](#requestaccess)
1. [Next steps](#nextsteps)

<a name="signup"></a>
# Sign Up for a Cedexis Account
If you haven't done so already, sign up for a [Cedexis account](https://portal.cedexis.com/public/signup.html).  If you've already got a Cedexis Portal account, go to the next step. 

<a name="requestaccess"></a>
# Request API Access
The new version of the Cedexis API is currently in beta and access is disabled by default.  You'll need to contact us explicitly to get access to it.  To request access, send an email to <dev@cedexis.com> entitled "New API Beta Access" that includes the email address associated with your Cedexis Portal account.

<a name="nextsteps"></a>
# Next Steps
Once we enable your API access, you can proceed to [Access Control](02_accesscontrol.md) to learn how to write a program that can securely access the API. 