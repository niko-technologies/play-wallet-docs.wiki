## Top up card

Method top ups card by id

| param                 | description                                           | type             |
| --------------------- | ----------------------------------------------------- | ---------------- |
| email                 | user`s email                                          | string           |
| amount                | top-up amount                                         | number           |
| cardId                | card ID for top-up                                    | string           |

Request:

```http
POST /play-wallet/card/top-up

Date: {{DATE_IN_MS}}
X-API-KEY: {{YOUR_PUBLIC_KEY}}
Authorization: Bearer {{CALCULATED_SIGNATURE}}
Content-type: application/json

{
  "email": "john.doe@elegro.eu",
  "requestedAmount": 100,
  "cardId": "card-id-in-uuid-format"
}
```

Response:

```json
{
  "message": "Transaction successfully created"
}
```