## Overview

* [List all accounts](#list_accounts)
* [Account details](#account_details)
* [Create a new account](#account_create)
* [List all channels](#channel)
* [List all supported locales](#locale)
* [List all supported currencies](#currency)
* [List all supported countries for account creation](#country)

## <a id="list_accounts"></a>List all accounts - /admin/account.json (GET)

Returns a list of account ids.

### Arguments

None

## <a id="account_details"></a>Account details - /admin/account/<accountId>.json (GET)

Returns the details for the given `accountId`.

### Arguments

* **accountId** - in the URL - the id of the account to get detailed information about

## <a id="account_create"></a>Create a new account - /admin/account.json (POST)

Returns is the details for the new account.

### Arguments

* **name** - Name of account
* **language** - Language of account, see [the list of locales](#locale)
* **emails** - A list of email addresses for new users of the new account
* **billingCurrency** - The billing currency used for the account, see [the list of currencies](#currency)
* **taxRate** - The tax rate used on the account, see [the list of tax rates](#tax_rate)
* **country** - The country the new account will exist in, see [the list of countries](#country)

### Example response

```json
{
    "account": {
        "customers": [
            {
                "accountId": 10386, 
                "created": 1309380082587, 
                "customerLanguage": "en", 
                "customerName": "something10", 
                "id": "10386", 
                "modified": 1309380082587, 
                "zoneId": 1
            }
        ], 
        "id": 10386, 
        "name": "something10", 
        "users": [
            {
                "accountId": 10386, 
                "created": 1309380082587, 
                "email": "somethin10@yada.com", 
                "id": "1080", 
                "lastLoginLocation": null, 
                "lastLoginTime": null, 
                "modified": 1309380082587
            }, 
            {
                "accountId": 10386, 
                "created": 1309380082587, 
                "email": "something10@cedexis.com", 
                "id": "1079", 
                "lastLoginLocation": null, 
                "lastLoginTime": null, 
                "modified": 1309380082587
            }
        ], 
        "zoneId": 1
    }, 
    "success": true
}
```

## <a id="channel"></a>Channels - /admin/channel.json (GET)

Returns the list of channels.

### Example response

```json
{
    "channels": [
        {
            "comment": "", 
            "contactName": "Marty Kagan", 
            "emailAddress": "billing@cedexis.com", 
            "id": 3, 
            "invoiceFooter": "", 
            "invoiceInstructions": "Payment due on receipt in US dollars\r\nPlease make checks payable to Cedexis Inc.\r\nIf you have any questions please contact us at billing@cedexis.com", 
            "language": "en", 
            "name": "Cedexis Inc.", 
            "payableToName": "Cedexis Inc.", 
            "phoneNumber": "503-927-4953", 
            "postalAddress": {
                "address1": "1125 SE Division St. #210", 
                "address2": "", 
                "city": "Portland", 
                "country": {
                    "countryCode": "US", 
                    "countryName": "USA", 
                    "created": 1297192097199, 
                    "createdStrGMT": "Tue, 08 Feb 2011 19:08:17 GMT", 
                    "id": "2", 
                    "modified": 1301285244835, 
                    "modifiedStrGMT": "Tue, 08 Feb 2011 19:08:17 GMT", 
                    "selfServiceDefault": true, 
                    "version": 0
                }, 
                "postalCode": "97202", 
                "stateProvinceRegion": "OR"
            }
        }, ...
    ], 
    "success": true
}
```

## <a id="locale"></a>Supported Languages - /admin/language.json (GET)

Returns a list of supported locales.

### Example response

```json
{
    "languages": [
        "en", 
        "fr"
    ], 
    "success": true
}
```

## <a id="currency"></a>Supported currencies - /admin/currency.json (GET)

Returns a list of supported currencies.

### Example response

```json
{
    "currencies": [
        "EUR", 
        "USD"
    ], 
    "success": true
}
```

## Supported Tax Rates - /admin/taxrate.json (GET)

Returns a list of supported tax rates.

### Example response

```json
{
    "success": true, 
    "taxRates": [
        {
            "id": 1, 
            "name": "France", 
            "rate": 19.600000000000001
        }, 
        {
            "id": 2, 
            "name": "None", 
            "rate": 0.0
        }
    ]
}
```

## <a id="country"></a>Supported Countries - /admin/country.json (GET)

Returns a list of supported countries.

### Example response

```json
{
    "countries": [
        {
            "countryCode": "FR", 
            "countryName": "France", 
            "id": 1
        }, 
        {
            "countryCode": "US", 
            "countryName": "USA", 
            "id": 2
        }, ...
    ], 
    "success": true
}
```