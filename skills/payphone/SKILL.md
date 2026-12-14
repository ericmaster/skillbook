---
name: payphone
description: "Integrate or verify Payphone API Sale (token, store id, IVA cents, charge status, callbacks). Use when a task mentions Payphone, storeId, API Sale, or a Payphone payment request."
---

# Payphone API Sale

Charge a registered Payphone user from the server. The browser never sees the
token or the store id. Docs: [API Sale](https://docs.payphone.app/api-sale)
and [credentials](https://docs.payphone.app/configuracion-de-ambiente-y-credenciales).
Field behavior that the docs omit is in [references/field-notes.md](references/field-notes.md).
Request and status fields are in [references/api-sale.md](references/api-sale.md).

## Credentials

Use two server secrets only:

- Bearer token from the application's **Credenciales** tab.
- `storeId` from **Solicitud de compañía → Listado de tiendas**, the row for that application.

The digits in the label "Token para …" are not the store id. Identificador,
Id Cliente, Clave secreta, and Contraseña de codificación on **Detalles** are
not API Sale credentials. A company can have more than one store; use the
store named for the application. Prueba and Producción credentials are
different applications; do not reuse a test token on a live charge.

## Charge

1. Convert an Ecuador mobile to local `09XXXXXXXX` and `countryCode` `593`.
2. Send integer cents. `amount` must equal `amountWithoutTax + amountWithTax + tax + service + tip`. For a 15% IVA-inclusive total, `tax = round(total * 15 / 115)` and `amountWithTax = total - tax`, with `amountWithoutTax` 0.
3. `POST https://pay.payphonetodoesposible.com/api/Sale` with `Authorization: Bearer` and `Content-Type: application/json`. `clientTransactionId` is unique and at most 40 characters.
4. Success is HTTP 201 with `{ "transactionId": number }`. That push is a real payment request. It expires and becomes canceled after 5 minutes.
5. Prefer `errors[].message` over the generic `message`.

## Confirm

Do not mark paid from the callback alone. `GET /api/Sale/{transactionId}` or
`GET /api/Sale/client/{clientTransactionId}` with the same bearer and
`Accept-Language: es`. Stay under 30 GETs per minute. `statusCode` 1 is
pending, 2 is canceled, 3 is approved. Require status 3, the same
`clientTransactionId` when Payphone returns one, and the same cent amount as
the order. The callback may be GET or POST and may send `id` plus
`clientTransactionId` or `clientTransactionID`.

## Verify a new store id

Prove the token with a GET for an unknown `clientTransactionId` (404, error
code 20). Prove the store only with a POST to a Payphone user registered on
that same application: a fake store returns error code 100, and the saved
store returns 201. An unregistered number returns error code 120 before the
store is checked. Use a tester from **Probadores**, then reject the request
or let it expire. Do not print the token, the store id, or the phone.
