This is the technical writing portfolio of Nelly.

# Samples Stripe API Documentation
## Introduction

--> what is Stripe; what is the API about; use the API for finance management of online store
## How to Connect to the Stripe API?
To connect to the API Stripe, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com to be able to get full access.

## How to authenticate to the Stripe API
go there, do that, obtain the API key
Stripe API supports the following types of authentication:
- test mode secret keys 
- live mode secret keys
Test mode secret keys have the prefix sk_test_ and live mode secret keys have the prefix sk_live_. Alternatively, you can use [restricted API keys](https://docs.stripe.com/keys#limit-access) for granular permissions.
## Requests and Responses of the Stripe API

What are the requests you can use...
what can you expect as a response

## Functionality
What can you do using the Stripe API?
As a dev using the Stripe API you can:
- Check balance on a credit card
- many more.....
### Balance
You can use the balance request to find out what is the availale amount on a credit card.

GET operation is possible for the request
End point for this opeation:
`{{baseUrl}}/v1/balance`

#### Responses will return standart code
Response code `200:OK`
400 Bad Request
`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "bgn",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "bgn",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"refund_and_dispute_prefunding": {`
        `"available": [`
            `{`
                `"amount": 0,`
                `"currency": "bgn"`
            `}`
        `],`
        `"pending": [`
            `{`
                `"amount": 0,`
                `"currency": "bgn"`
            `}`
        `]`
    `}`
`}`
#### Parameters:
`parameter1`- this is when you should use it; type; optional/mandatory; do we have prefixed values;enter an example
### Charges
