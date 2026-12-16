<!--
    This source file is part of the open source project
    ExpressionEngine User Guide (https://github.com/ExpressionEngine/ExpressionEngine-User-Guide)

    @link      https://expressionengine.com/
    @copyright Copyright (c) 2003-2024, Packet Tide, LLC (https://packettide.com)
    @license   https://expressionengine.com/license Licensed under Apache License, Version 2.0
-->

# Importing a License via the API

[TOC]

Importing a license into our system allows add-on developers to ensure that users who purchased their add-ons outside of our platform can validate their licenses. This documentation outlines the process for add-on developers to import licenses into our system.

## Requesting API Key

Before importing licenses, add-on developers must contact us to request an API key. The API key is necessary to authenticate requests made to our system. Once the API key is obtained, developers can proceed with the import process.

## API Endpoint

Send each license as a JSON object in a POST request to:

```
POST https://expressionengine.com/vendor-api/import-license
Content-Type: application/json
```

The endpoint is for server-to-server requests. It needs no cookies, session or CSRF token: the `auth_key` in the body is the only authentication. Fields sent as `application/x-www-form-urlencoded` are also accepted.

## Required Data

The following data fields are required when making a POST request to import a license:

- `auth_key`: This is the API key obtained from us. It is required for authentication purposes.
- `addon_shortname`: The short name of one of your add-ons listed on expressionengine.com.
- `customer_name`: The name of the customer who purchased the license. Up to 100 characters: letters (in any language), numbers, spaces, periods, commas, apostrophes, dashes and underscores.
- `email`: The email address of the customer, up to 100 characters.
- `license_key`: The license key associated with the purchase. Up to 255 characters: letters, numbers, dashes, underscores and spaces.
- `purchase_date`: The date when the license was purchased (format: 'YYYY-MM-DD').
- `expiration_date`: The expiration date of the license (format: 'YYYY-MM-DD').

## Optional Fields

In addition to the required fields, developers may include optional fields in the POST request:

- `notes`: Any additional notes or information related to the license, up to 5,000 characters.
- `price`: The price at which the license was purchased, as a number with up to two decimal places, such as `49.99`.

The whole request body may be up to 16 KB.

## Example Request

```json
{
    "auth_key": "your_api_key",
    "addon_shortname": "your_addon_shortname",
    "customer_name": "John Doe",
    "email": "john.doe@example.com",
    "license_key": "ABC123XYZ",
    "purchase_date": "2024-01-15",
    "expiration_date": "2025-01-15",
    "notes": "This is a test license import.",
    "price": 49.99
}
```

The same request with curl:

```
curl https://expressionengine.com/vendor-api/import-license \
  -H "Content-Type: application/json" \
  -d '{"auth_key": "your_api_key", "addon_shortname": "your_addon_shortname", "customer_name": "John Doe", "email": "john.doe@example.com", "license_key": "ABC123XYZ", "purchase_date": "2024-01-15", "expiration_date": "2025-01-15"}'
```

Importing the same `email`, `license_key` and add-on again updates the earlier import instead of creating a second license, so a request that failed partway can safely be sent again.

## Response

Every response is JSON with a `success` flag and a `message`. Validation failures also include an `errors` object keyed by field name.

```json
{"success": true, "message": "Successfully imported"}
```

```json
{
    "success": false,
    "message": "invalid data",
    "errors": {
        "expiration_date": {"callback": "expiration_date should be a date in the format yyyy-mm-dd"}
    }
}
```

| Status | Meaning |
| ------ | ------- |
| `200` | The license was imported. |
| `400` | The body could not be read, or required fields are missing (`missing data`). |
| `401` | The `auth_key` is missing or not recognized (`unauthorized`). |
| `403` | The `addon_shortname` is not one of your add-ons. |
| `405` | The request was not a POST. |
| `413` | The body is larger than 16 KB. |
| `415` | The body is not JSON or form fields. |
| `422` | A field failed validation; see `errors`. |
| `429` | A rate limit was reached; wait the number of seconds in the `Retry-After` header. |
| `500` | The license could not be saved. Try again later, and contact us if it keeps happening. |

## Rate Limits

The API is meant for importing licenses as they are sold, not for bulk migrations. Each vendor may import:

- 30 licenses per minute
- 500 licenses per day (UTC)

Each IP address may make 60 requests per minute. After 5 requests with a missing or wrong `auth_key` within 15 minutes, that address is blocked for the rest of the 15 minutes, even for requests with a valid key.

A request over any limit gets a `429` response with a `Retry-After` header. Wait that many seconds before sending more.

## Importing Many Licenses

To import more licenses than the daily limit allows, such as all of your past sales, email them to us as a CSV file instead. Use these columns:

```
name, email, license_key, purchase_date, expiration_date, price, notes
John Doe, john.doe@example.com, ABC123XYZ, 2024-01-15, 2025-01-15, 49.99, Any additional notes
```
