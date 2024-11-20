This is a tech writing portfolio.


- Sample Stripe API Documentation
## Introduction
-> what is Stripe

## How to Connect to the Stripe API
To connect the Stripe API, you need to use the API base URL: https://api.com base URL.
You'll need to sign up for a Stripe account to be able to get full access.

## How to authenticate your Stripe API
Go to Stripe and search for "secret API key". Click to reveal the secret key then click the key to copy it.
Stripe API supports the following types of authentication:
-list
-list

## Requests and Responses
Explain the kinds of requests you can send and the responses you can expect to receive.

## Functionality
Explain what you can actually do with the API.

As a developer using the Stripe API, you can:
-Check the balance on a credit card.

### Balance
You can use the balance request to find the available credit card spend amount.

Only the `GET` operation is possible.
Endpoint: `{{baseUrl}}/v1/balance`

Responses will return standard codes.

Response code `200: OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

#### Parameters:

`parameter1` - this is when you should use it; type (integer/string/JSON file etc.); optional/mandatory; do we have prefixed values; enter an example...
 