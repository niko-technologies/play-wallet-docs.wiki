## Get users list

Method returns users list.

Query params:
| param                 | description         | type          | default    |
| --------------------- | ------------------- | ------------- | ---------- |
| skip                  | items to skip       | number        | 0          |
| limit                 | items to take       | number        | 10         |

Request:

```http
GET /play-wallet/user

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
            "email": "test-user@gmail.com",
            "status": "ACTIVE",
            "createdAt": "2024-03-03T23:06:58.101Z"
        },
        {
            "email": "test-user2@gmail.com",
            "status": "UNCOMPLETED",
            "createdAt": "2024-03-01T13:58:11.584Z"
        }
  ]
}
```

## Get user active cards

Returns user active cards that ready to top up.

Query params:
| param                 | description         | type          |
| --------------------- | ------------------- | ------------- |
| email                 | items to skip       | number        |

Request:

```http
GET /play-wallet/user/active-cards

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
        "items": [
            {
                "pan": "5373 24** **** 4210",
                "type": "VIRTUAL",
                "id": "907d7c6a-4e85-4a45-8da8-116f6c2d41fd",
                "balance": 0,
                "currency": "EUR"
            }
        ],
        "count": 1
    }
}
```

## Create user

Method creates user with card. If `requestedAmount` is `0` card will not be top uped.

| param                 | description                                           | type          |
| --------------------- | ----------------------------------------------------- | ---------------- |
| email                 | user`s email                                          | sting            |
| phone                 | user`s phone                                          | string           |
| firstName             | user`s first name                                     | string           |
| lastName              | user`s last name                                      | string           |
| requestedAmount       | top-up amount                                         | number           |
| paymentCurrencyCode   | top-up currency (EUR)                                 | string           |


Request:

```http
POST /play-wallet/user

Date: {{DATE_IN_MS}}
X-API-KEY: {{YOUR_PUBLIC_KEY}}
Authorization: Bearer {{CALCULATED_SIGNATURE}}
Content-type: application/json

{
  "email": "john.doe@elegro.eu",
  "phone": "+447700900594",
  "firstName": "John Doe",
  "lastName": "John Doe",
  "requestedAmount": 100,
  "paymentCurrencyCode": "EUR"
}
```

Response:

```json
{
  "status": "success"
}
```