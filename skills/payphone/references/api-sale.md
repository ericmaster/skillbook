# API Sale

Base URL: `https://pay.payphonetodoesposible.com`.

## POST `/api/Sale`

Headers: `Authorization: Bearer <token>`, `Content-Type: application/json`.

| Field | Rule |
|---|---|
| `phoneNumber` | Local `09XXXXXXXX` |
| `countryCode` | `593` |
| `amount` | Integer cents, sum of the amount parts |
| `amountWithoutTax`, `amountWithTax`, `tax`, `service`, `tip` | Integer cents. Unused parts are 0 |
| `currency` | `USD` |
| `clientTransactionId` | Unique, max 40 characters |
| `storeId` | Store UUID from Payphone Developers |
| `reference` | Short reason, max 120 characters |
| `timeZone` | `-5` for Ecuador |
| `responseUrl` | Optional. Payphone calls it on approve or reject with `id` and `clientTransactionID` |

Success body: `{ "transactionId": number }`. Observed success status: 201.

Error body: `message`, `errorCode`, and `errors[]` of `{ message, errorCode }`.
Show `errors[0].message`.

## GET status

- `/api/Sale/{transactionId}`
- `/api/Sale/client/{clientTransactionId}`

Headers: `Authorization: Bearer <token>`, `Accept-Language: es`. Limit 30
requests per minute.

`statusCode`: 1 pending, 2 canceled, 3 approved. `transactionStatus` is
`Approved` or `Canceled` in the docs. Compare `amount` in cents with the
order. Use `authorizationCode` as the payment reference when it is present.
