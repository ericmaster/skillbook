# Field notes

Update this file when a live call disagrees with the docs. Do not record
secret values, phone numbers, or store ids.

## 2026-12-11 — credential screens

- **Credenciales** shows one long bearer token. The label is "Token para" plus a 13-digit number. That number is not `storeId`.
- **Detalles** shows Identificador, Id Cliente, Clave secreta, and Contraseña de codificación. API Sale does not use them.
- **Solicitud de compañía → Listado de tiendas** (list icon on the application row) shows one UUID `storeId` per store. A company row and an application row can both be present. Charge with the application store.
- The Prueba / Producción switch changes which token and store belong together.

## 2026-12-11 — probes against the Prueba application

| Call | Result |
|---|---|
| `GET /api/Sale/client/<unknown>` with a valid token | 404, error code 20, "La transacción no existe…" |
| `POST /api/Sale` with a missing or too-short phone | 400, model field `PhoneNumber`. Store is not evaluated |
| `POST` with a formatted mobile that is not a Payphone user | 404, error code 120, "este número no está registrado en Payphone". Same result for a fake store and a real store |
| `POST` with a tester on that application and a fake store UUID | 404, error code 100, "La tienda asociada no existe" |
| `POST` with that tester and the application store | 201 and `transactionId`. The tester receives a push for the amount |

A 201 is a real request. It stays pending for 5 minutes, then Payphone cancels it. Reject it in the app when the probe is done.

Error code 2061 ("El cliente tiene transacciones pendientes con su local") is the documented conflict when that user already has a pending charge. Wait for expiry or rejection before sending another.
