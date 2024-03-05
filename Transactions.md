## Get main account operations

Returns list of main accoutn operations

Query params:
| param                 | description         | type          | default    |
| --------------------- | ------------------- | ------------- | ---------- |
| skip                  | items to skip       | number        | 0          |
| limit                 | items to take       | number        | 10         |

Request:

```http
GET /play-wallet/transaction

Date: {{DATE_IN_MS}}
X-API-KEY: {{YOUR_PUBLIC_KEY}}
Authorization: Bearer {{CALCULATED_SIGNATURE}}
Content-type: application/json

{}
```

Response:

```json
{
    "data": [
        {
            "id": "65e1b9ba5ce8b5b50ee8f65e",
            "type": "Top up from wallet",
            "amount": 100,
            "currencyCode": "EUR",
            "status": "success",
            "createdAt": "2024-03-04T23:37:26.627Z"
        },
        {
            "id": "65e509b696479f001b07e025",
            "type": "Casino charge",
            "amount": -1,
            "currencyCode": "EUR",
            "status": "success",
            "createdAt": "2024-03-03T23:37:26.627Z"
        },
        {
            "id": "65e1cb032f4135001a9d3f9e",
            "type": "Casino charge",
            "amount": -5,
            "currencyCode": "EUR",
            "status": "init",
            "createdAt": "2024-03-01T12:33:07.857Z"
        }
    ]
}
```

## Get main account balance

Returns main account balance

Request:

```http
GET /play-wallet/main-balance

Date: {{DATE_IN_MS}}
X-API-KEY: {{YOUR_PUBLIC_KEY}}
Authorization: Bearer {{CALCULATED_SIGNATURE}}
Content-type: application/json

{}
```

Response:

```json
{
    "data": {
        "balance": 289
    }
}
```