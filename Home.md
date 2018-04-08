# Welcome to the converter wiki!
Converter API provides a convenient way to know the current currency exchange rates.
* It supports 168 currency types
* It uses JSON data format
* Data is updated hourly
* Unlimited usage

### DOCUMENTATION:

the API has 3 endpoints :

1. https://fierce-depths-72735.herokuapp.com

This API endpoint return the latest currency exchange rates with base currency value as EUR

Sample response

`{`<BR>`
    "success": true,`<BR>`
    "timestamp": 1519296206,`<BR>`
    "base": "EUR",`<BR>`
    "date": "2018-04-08",`<BR>`
    "rates": {`<BR>`
        "AUD": 1.566015,`<BR>`
        "CAD": 1.560132,`<BR>`
        "CHF": 1.154727,`<BR>`
        "CNY": 7.827874,`<BR>`
        "GBP": 0.882047,`<BR>`
        "JPY": 132.360679,`<BR>`
        "USD": 1.23396,`<BR>`
    [...]`<BR>`
    }`<BR>`
}`

................................................................................................................

2. https://fierce-depths-72735.herokuapp.com/convert 

This API endpoint is used to convert a currency value to another currency value

Sample Request : https://fierce-depths-72735.herokuapp.com/convert?from=usd&to=inr

Sample Response : 

`{`<BR>`
"success":true,`<BR>`
"status":"ok",`<BR>`
"from":1,`<BR>`
"to":64.91997613924525`<BR>`
} `

...............................................................................................................

3. https://fierce-depths-72735.herokuapp.com/base

This API end point returns the all the currency exchange rate of the provided base currency

Sample Request :  https://fierce-depths-72735.herokuapp.com/base?cur=inr

Sample Response : 

`{`<BR>`
    "success": true,`<BR>`
    "timestamp": 1519296206,`<BR>`
    "base": "INR",`<BR>`
    "date": "2018-04-08",`<BR>`
    "rates": {`<BR>`
           "AED":0.05657579599176452,`<BR>`
           "AFN":1.0674677339529952,`<BR>`
           "ALL":1.617367815317202,`<BR>`
           "AMD":7.393099281819567,`<BR>`
    [...]`<BR>`
    }`<BR>`
}`
