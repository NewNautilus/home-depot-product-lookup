[Home Depot Product Lookup](https://apify.com/maplerope44/home-depot-product-lookup?fpr=data)

# Overview

The Product Lookup API allows you to retrieve real-time pricing and availability for any product by providing a product ID and zip code. This API helps users check stock levels and compare prices across nearby locations, making it ideal for shoppers, contractors, and businesses that need up-to-date inventory information.

# Free Users

Free Users are limited to a maximum of 20 lookups per day and up to 100 lookups per month. Please reach out if you need additional requests to validate your use case.

## IMPORTANT

This actor is currently using an **introductory** reduced pricing for V2.

# Key Features

- Real-Time Data: Get the latest price and availability for products.
- Location-Based Results: Enter a zip code to see stock levels at nearby stores.
- Efficient Shopping: Compare pricing across multiple locations to find the best deal.
- Easy Integration: Simple API request format for quick implementation in apps, tools, or websites.

Whether you're planning a DIY project, managing supplies for a business, or just looking for the best price at your local store, this API makes it easy to find the information you need in seconds.

**COMING SOON**

- Batch requests with multiple product ids.
- Price Change Notifications

# Input Schema

**IMPORTANT**

Runtime may vary significantly depending on caching. Set the timeout to at least **120s** to prevent Apify from timing out the request before a response is returned.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `zip` | string | yes | The zip code for the product location. |
| `productId` | string | yes | The unique identifier of the product. |
| `noWait` | boolean | no | If set, an asyncId will be returned immediately for later polling. |
| `callback` | string | no | If set, an asyncId will be returned immediately and the results will be provided via the callback. |

> Returns the product details directly if the lookup completes quickly.

## Asynchronous Lookup

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `asyncId` | string | yes | An ID obtained from a previous lookup request when a timeout occurs. Use this to retrieve the product results once available. |

> If the initial lookup takes too long, the response will return an `asyncId` instead of product data. Use this `asyncId` to request the results later.

# Output Schema

## Successful Synchronous Response

If the timeout doesn't elapse and the results are available, the below sample output schema applies.

```
{
  "asyncId": "string",
  "status": 200,
  "stores": {
    "STORE_ID": {
      "id": "string",
      "name": "string",
      "address": "string",
      "city": "string",
      "state": "string",
      "zip": "string",
      "phone": "string",
      "distance": "number",
      "hours": {
        "mon": {
          "open": "string",
          "close": "string"
        },
        "tue": {
          "open": "string",
          "close": "string"
        },
        "wed": {
          "open": "string",
          "close": "string"
        },
        "thu": {
          "open": "string",
          "close": "string"
        },
        "fri": {
          "open": "string",
          "close": "string"
        },
        "sat": {
          "open": "string",
          "close": "string"
        },
        "sun": {
          "open": "string",
          "close": "string"
        }
      },
      "products": {
        "PRODUCT_ID": {
          "name": "string",
          "description": "string",
          "url": "string",
          "imageUrl": "string",
          "quantityAvailable": number,
          "priceCentsPerUnit": number,
          "salePriceCentsPerUnit": number,
          "bulkQuantityRequired": number,
          "bulkPriceCentsPerUnit": number
        }
      }
    }
  }
}
```

## Asynchronous Response (Timeout, noWait is true, or callback is set)

```
{
  "asyncId": "abcd-1234-efgh-5678"
  "status": 202 | 206
}
```

## Product Lookup Result Response (when asyncId is passed in)

```
{
  "asyncId": "abcd-1234-efgh-5678"
  "status": 202 | 206
}
```

A 202 will be returned if the request has not started yet.
A 206 will be returned if the request is in progress.
If the data is ready, the Successful Synchronous Response above will be returned instead.

# Support

For issues or assistance, contact support via Apify or email [**help@maplerope.com**](mailto:help@maplerope.com).