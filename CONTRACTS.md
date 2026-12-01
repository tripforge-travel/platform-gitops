# TripForge service contracts (v0.1.0)

The agreed request/response shapes for every synchronous call between TripForge services and the payload of
every Kafka topic. This is the reference for the teams; each service's README describes its own side in more
detail. When a contract changes, change this file in the same pull request.

## Conventions (all services)

- HTTP/JSON. Every service listens on port 8080 at `http://<service>.tripforge-<team>.svc.cluster.local:8080`.
  Callers take each base URL from a `<NAME>_URL` env var (`FLIGHTS_URL`, `PRICING_URL`, ...).
- Errors are RFC 7807 problem details (`application/problem+json`: `type`, `title`, `status`, `detail`).
- Unknown JSON fields are ignored by every reader, so a producer may add fields without breaking consumers.
- **Customer ids** are `cust-%06d` everywhere (`cust-000042`). auth and customer both seed `cust-000001` ...
  `cust-<count>`.
- **Item ids** are per inventory service: flights `FL%05d` (`FL00001`), hotels `HT%05d`, cars `CR%05d`.
- **Item types** are `FLIGHT`, `HOTEL`, `CAR` (pricing and booking also accept lower case).
- **Currencies** are ISO 4217 codes, upper case. Money is a JSON number with 2 decimals (0 for JPY/KRW/HUF
  after conversion).
- **Dates** are ISO `yyyy-MM-dd`; instants in HTTP bodies are ISO-8601 UTC strings.
- **Units** (what a price is multiplied by): seats for a flight, room-nights for a hotel (rooms x nights),
  car-days for a car (cars x days).
- **Loyalty tiers**: `BLUE`, `SILVER`, `GOLD`, `PLATINUM`, owned by loyalty (`loyalty.tiers`, discounts 0 / 2 /
  5 / 10 %). pricing's `pricing.tier-discounts` mirrors them (0 / 0.02 / 0.05 / 0.10).
- **Customer identity**: gateway verifies the token with auth and passes the customer on as the
  `X-Customer-Id` header on every routed call; for `search` and `booking` it also sets `customerId` in the JSON
  body (overriding what the client sent). Downstream services read the customer from the body or path; the
  header is informational. gateway also forwards `Accept`, `Accept-Language` and `Idempotency-Key`.

## Synchronous calls

### Client -> gateway (public API)

Every route except `POST /api/v1/login` needs `Authorization: Bearer <token>`: `401` (with
`WWW-Authenticate: Bearer`) when missing or not valid, `503` when auth cannot be asked. Downstream answers
(status, body, `Content-Type`, `Location`, `Cache-Control`, `ETag`, `Retry-After`) are passed through unchanged;
`502` when a downstream service is unreachable, `504` when it times out.

| Method | Path | Routed to |
|---|---|---|
| `POST` | `/api/v1/login` | auth `POST /login` |
| `POST` | `/api/v1/logout` | auth `POST /logout` (with the caller's `Authorization`) |
| `POST` | `/api/v1/search` | search `POST /search` (body `customerId` set) |
| `POST` | `/api/v1/bookings` | booking `POST /bookings` (body `customerId` set) |
| `GET` | `/api/v1/bookings/{id}` | booking `GET /bookings/{id}` |
| `GET` | `/api/v1/me` | customer `GET /customers/{customerId}` |
| `PUT` | `/api/v1/me` | customer `PUT /customers/{customerId}` |
| `GET` | `/api/v1/me/trips` | itinerary `GET /trips?customerId={customerId}` |
| `GET` | `/api/v1/me/loyalty` | loyalty `GET /accounts/{customerId}` |

### gateway -> auth

`POST /login`
- request: `{"email": "customer000042@tripforge.test", "password": "..."}`
- `200`: `{"accessToken": "<JWS>", "tokenType": "Bearer", "expiresIn": 3600, "expiresAt": "<instant>", "customerId": "cust-000042"}`
- `401` wrong email or password; `400` invalid body.

`POST /tokens/verify` (every public call)
- request: `{"token": "<JWS>"}`
- `200` always for a well-formed request: `{"active": true, "customerId": "cust-000042", "sessionId": "<uuid>", "expiresAt": "<instant>"}`;
  an invalid, expired or revoked token is `{"active": false}`.
- `400` malformed body. gateway treats any other 4xx as "not valid" and a 5xx as "auth unavailable" (`503`).

`POST /logout`
- token as `Authorization: Bearer <token>` or body `{"token": "..."}`
- `204` session ended; `400` no token; `401` token not valid.

### search -> flights / hotels / cars (in parallel)

`GET /items` returns a JSON array of items, cheapest first. search relies on each item's `id`, `fare` (base
fare per unit) and `currency`, and passes the whole item through to its caller.

| Service | Query | Item fields |
|---|---|---|
| flights | `origin`, `destination` (3-letter city codes), `date`, `passengers` (default 1), `limit` (default 50, max 200) | `id, flightNumber, airline, origin, destination, departureTime, durationMinutes, fare, currency, date, departure, arrival, seatsAvailable` |
| hotels | `city`, `checkIn`, `checkOut` (1-30 nights), `rooms` (default 1), `limit` | `id, name, city, stars, address, fare, currency, checkIn, checkOut, nights, roomsAvailable` |
| cars | `city`, `pickupDate`, `dropoffDate` (1-30 days), `category` (optional), `limit` | `id, company, city, category, model, passengers, fare, currency, pickupDate, dropoffDate, days, carsAvailable` |

- `200` (possibly `[]`); `400` invalid query.
- `GET /items/{id}` returns one item (the same fields; the availability fields only when the dates are given as
  query parameters: flights `date`, hotels `checkIn`+`checkOut`, cars `pickupDate`+`dropoffDate`). `404` unknown id.

### search -> pricing, booking -> pricing

`POST /quotes`
- request:
  ```json
  {"customerId": "cust-000042", "currency": "GBP",
   "items": [{"type": "FLIGHT", "itemId": "FL00001", "fare": 412.50, "currency": "GBP", "units": 1},
             {"type": "HOTEL",  "itemId": "HT00012", "fare": 150.00, "currency": "USD", "units": 7}]}
  ```
  - `customerId` optional (no loyalty discount without it).
  - `currency` optional: the currency to quote in. search omits it (quotes come in `pricing.currency`, USD, and
    search converts them); booking sends the booking's currency, which is what the card is charged in.
  - per item: `fare` = base fare per unit and `currency` = the fare's currency, both as the inventory service
    returned them; `units` as defined above (default 1). Up to 500 items.
- `201`: the quote, lines in the order of the request's items:
  ```json
  {"id": "<uuid>", "customerId": "cust-000042", "currency": "GBP", "tier": "GOLD", "total": 1525.31,
   "lines": [{"type": "FLIGHT", "itemId": "FL00001", "units": 1, "fare": 412.50, "fareCurrency": "GBP",
              "unitPrice": 412.50, "base": 412.50, "discount": 20.63, "taxes": 47.02, "fees": 11.85, "total": 450.74}, ...],
   "createdAt": "<instant>", "expiresAt": "<instant>"}
  ```
  search reads `id`, `currency`, `lines[].total`; booking reads `id`, `total`, `currency`.
- `400` invalid body; `422` a fare currency without an exchange rate; `502` currency unavailable.

`GET /quotes/{id}` -> `200` the same quote for 30 minutes after it was made, `404` after that.

### search -> currency, pricing -> currency

`POST /convert` (search: all prices of one search in one call)
- request: `{"to": "GBP", "amounts": [{"currency": "USD", "amount": 451.00}, ...]}` (up to 1000)
- `200`: `{"to": "GBP", "results": [{"currency": "USD", "amount": 451.00, "rate": 0.79, "converted": 356.29}, ...], "ratesUpdatedAt": "<instant>"}`,
  results in the order of `amounts`.
- `400` unknown currency.

`GET /rates?base=USD` (pricing; cached)
- `200`: `{"base": "USD", "rates": {"EUR": 0.92, "GBP": 0.79, ...}, "updatedAt": "<instant>"}` (units of each
  currency per 1 `base`).
- `400` unknown currency.

### pricing -> loyalty

`GET /tiers/{customerId}` (cached)
- `200`: `{"customerId": "cust-000042", "tier": "GOLD", "discountPercent": 5}`. A customer with no loyalty
  activity gets the base tier (`BLUE`, 0). pricing applies its `pricing.tier-discounts[tier]`.
- pricing treats a `404` as tier `NONE` (no discount) and an unreachable loyalty as "no discount".

### booking -> flights / hotels / cars

Holds. The paths are the same on the three services; the body names the dates and quantity per service.
booking passes its booking id (a UUID) as `bookingId`; `booking.cancelled` is matched on it.

`POST /holds`

| Service | Request |
|---|---|
| flights | `{"bookingId": "<uuid>", "itemId": "FL00001", "date": "2027-03-12", "seats": 1}` (seats 1-9) |
| hotels | `{"bookingId": "<uuid>", "itemId": "HT00012", "checkIn": "2027-03-12", "checkOut": "2027-03-19", "rooms": 1}` (rooms 1-9, 1-30 nights) |
| cars | `{"bookingId": "<uuid>", "itemId": "CR00007", "pickupDate": "2027-03-12", "dropoffDate": "2027-03-19", "cars": 1}` (cars 1-5, default 1; 1-30 days) |

- `201`: the hold, `{"id": "<uuid>", "bookingId": "...", "itemId": "...", <the request's dates and quantity>, "status": "HELD", "expiresAt": "<instant>"}`.
  booking reads `id` and `status`.
- `404` unknown item; `409` not enough left on a day; `400` invalid body.

`POST /holds/{id}/confirm` -> `200` the hold with `status: CONFIRMED` (repeating it is a no-op); `409` the
hold expired or was released; `404` unknown hold.

`DELETE /holds/{id}` -> `200` the hold with `status: RELEASED` (releasing a hold that is no longer active does
nothing); `404` unknown hold.

`GET /items/{id}` (no query parameters) -> `200` the item; booking reads `fare` and `currency` to price it.

### booking -> customer

`GET /customers/{id}/travellers`
- `200`: `[{"id": "cust-000042-t0", "firstName": "Ava", "lastName": "Smith", "dateOfBirth": "1990-05-01", "nationality": "GB", "documentNumber": "P12345678", "relationship": "SELF"}, ...]`;
  booking reads `id`, `firstName`, `lastName`.
- `404` unknown customer (booking then declines).

### booking -> fraud

`POST /scores`
- request: `{"bookingId": "<uuid>", "customerId": "cust-000042", "amount": 1525.31, "currency": "GBP", "cardToken": "tok_visa", "itemCount": 3}`
  (`currency` upper case; `cardToken` and `itemCount` optional)
- `201`: `{"id": "<uuid>", "bookingId": "...", "score": 10, "decision": "APPROVE", "matchedRules": ["..."], "scoredAt": "<instant>"}`;
  `decision` is `APPROVE`, `REVIEW` or `DECLINE`; booking declines on `DECLINE`.
- `400` invalid body.

### booking -> payments

`POST /charges`
- request: `{"bookingId": "<uuid>", "customerId": "cust-000042", "amount": 1525.31, "currency": "GBP", "cardToken": "tok_visa"}`
- `201`: `{"id": "<uuid>", "bookingId": "...", "customerId": "...", "amount": 1525.31, "currency": "GBP", "status": "APPROVED", "refundedAmount": 0, "declineCode": null, "createdAt": "<instant>", "updatedAt": "<instant>"}`;
  `status` `APPROVED` or `DECLINED` (with `declineCode`). booking reads `id`, `status`, `declineCode`.
- `502` the provider failed (body has `chargeId`); `400` invalid body.

`GET /charges/{id}` -> `200` the charge; `404` unknown.

`POST /refunds`
- request: `{"chargeId": "<uuid>", "amount": 1525.31, "reason": "booking failed: ..."}` (`amount` optional:
  the rest of the charge)
- `201`: `{"id": "<uuid>", "chargeId": "...", "amount": 1525.31, "currency": "GBP", "status": "SUCCEEDED", "reason": "...", "createdAt": "<instant>"}`;
  booking reads `id`.
- `404` unknown charge; `409` not refundable or more than what is left; `502` the provider failed.

### payments -> provider-sim (in perf: the same pod, `PROVIDER_URL=http://localhost:8080/sim`)

`POST /charges`: `{"reference": "<charge id>", "amount": 1525.31, "currency": "GBP", "cardToken": "tok_visa"}`
-> `200` `{"id": "sim_ch_...", "outcome": "APPROVED" | "DECLINED", "declineCode": "..."}`.
`POST /refunds`: `{"chargeRef": "sim_ch_...", "amount": 1525.31, "currency": "GBP", "reference": "<charge id>"}`
-> `200` `{"id": "sim_rf_...", "outcome": "SUCCEEDED"}`. `401` with a wrong `Authorization: Bearer <api key>`.

### itinerary -> flights / hotels / cars

`GET /items/{id}` (no query parameters) for each item of a trip shown with `GET /trips/{id}`. Items carry no
status field: itinerary shows `currentStatus: ACTIVE` when the item is returned, `NOT_FOUND` on `404`, and
`UNKNOWN` when the lookup fails (the page still loads). Items of a cancelled trip show `CANCELLED` without a
lookup.

### Services called through gateway

- booking `POST /bookings`
  - request:
    ```json
    {"customerId": "cust-000042", "currency": "GBP",
     "items": [{"type": "FLIGHT", "itemId": "FL00001", "quantity": 1, "startDate": "2027-03-12"},
               {"type": "HOTEL",  "itemId": "HT00012", "quantity": 1, "startDate": "2027-03-12", "endDate": "2027-03-19"},
               {"type": "CAR",    "itemId": "CR00007", "startDate": "2027-03-12", "endDate": "2027-03-19"}],
     "payment": {"cardToken": "tok_visa"}}
    ```
    `startDate` = flight date / hotel check-in / car pick-up (required); `endDate` = check-out / drop-off
    (required for hotels and cars, ignored for flights); `quantity` = seats / rooms / cars (default 1).
  - `201` confirmed; `422` declined (an item unavailable, customer unknown, fraud, card declined); `502` a
    dependency failed. The body is the booking in every case:
    `{"id", "customerId", "status": "CONFIRMED" | "CANCELLED", "totalAmount", "currency", "items": [{"type", "itemId", "quantity", "startDate", "endDate", "holdId", "holdStatus"}], "travellers": [{"id", "firstName", "lastName"}], "quoteId", "chargeId", "refundId", "fraudScore", "reason", "createdAt", "updatedAt"}`;
    `400` invalid body.
- booking `GET /bookings/{id}` -> `200` the booking; `404`. `POST /bookings/{id}/cancel` -> `200` cancelled;
  `409` not confirmed; `502` refund failed (booking stays confirmed).
- search `POST /search`
  - request: `{"customerId": "cust-000042", "currency": "GBP", "origin": "LON", "destination": "NYC", "departDate": "2027-03-12", "returnDate": "2027-03-19", "travellers": 1, "flights": true, "rooms": 1, "car": true}`
    (defaults: currency USD, travellers 1, flights true, rooms 0, car false; stay 1-30 days)
  - `200`: `{"searchId", "currency", "flights": [R], "returnFlights": [R], "hotels": [R], "cars": [R], "warnings": ["hotels unavailable"], "cached": false, "searchedAt"}`
    where `R` = `{"id", "item": <the inventory item>, "price": {"amount", "currency"}, "quoteId"}`, at most 20
    per kind, cheapest first. A repeat within 5 minutes is answered from Redis (`cached: true`).
  - `400` invalid; `502` every requested kind failed, or prices could not be converted.
- customer `GET /customers/{id}` -> `200` `{"id", "firstName", "lastName", "email", "phone", "preferences": {"currency", "language", "seatPreference", "marketingOptIn"}, "travellers": [...], "createdAt", "updatedAt"}`; `404`.
  `PUT /customers/{id}` with `{"firstName", "lastName", "email", "phone", "preferences", "travellers"}` -> `200` the profile.
- itinerary `GET /trips?customerId=&page=&size=` -> `200` `{"trips": [T], "page", "size", "total"}`;
  `GET /trips/{id}` -> `200` `T` (items with `currentStatus`), `404`. `T` = `{"id" (= booking id), "customerId", "status": "CONFIRMED" | "CANCELLED", "items": [{"type", "itemId", "description", "startsAt", "endsAt", "price", "currency", "currentStatus"}], "totalAmount", "currency", "bookedAt", "cancelledAt"}`.
- loyalty `GET /accounts/{customerId}` -> `200` `{"customerId", "pointsBalance", "lifetimePoints", "tier", "nextTier", "pointsToNextTier", "recentTransactions": [...]}` (every customer has an account view).
  `POST /accounts/{customerId}/earn` `{"points"}` or `{"amount"}` (+ optional `bookingId`, `reference`, `description`) -> `200` the account;
  `POST /accounts/{customerId}/redeem` `{"points", "reference", "description"}` -> `200`, `409` not enough points.
- notifications `GET /messages?customerId=&page=&size=` -> `200` `{"messages": [{"id", "eventType", "customerId", "bookingId", "channel", "recipient", "subject", "body", "status", "sender", "sentAt"}], "page", "size", "total"}`.

## Kafka topics

All payloads are JSON (Spring Kafka `JsonSerializer`, no type headers), read by consumers as strings. Instants
in event payloads (`occurredAt`, `refundedAt`) are written by the serializer as epoch seconds with a fraction
(`1803456000.123456789`); dates are ISO strings. Every event has an `eventId` (consumers use it to ignore
redeliveries).

### `booking.confirmed` and `booking.cancelled`

- producer: booking (after the booking is saved), key = booking id.
- consumers: notifications, loyalty, itinerary (both topics); flights, hotels, cars (`booking.cancelled`).
- payload:
  ```json
  {"eventId": "<uuid>", "type": "booking.confirmed", "bookingId": "<uuid>", "customerId": "cust-000042",
   "status": "CONFIRMED", "totalAmount": 1525.31, "currency": "GBP",
   "items": [{"type": "FLIGHT", "itemId": "FL00001", "quantity": 1, "startDate": "2027-03-12", "endDate": null, "holdId": "<uuid>"},
             {"type": "HOTEL", "itemId": "HT00012", "quantity": 1, "startDate": "2027-03-12", "endDate": "2027-03-19", "holdId": "<uuid>"}],
   "reason": null, "occurredAt": 1803456000.123456789}
  ```
  `type` is the topic name. On `booking.cancelled`: `status` `CANCELLED`, `reason` set; `totalAmount` may be null when the
  booking was cancelled before it was priced, and `holdId` null for items never held.
- what each consumer uses: notifications `bookingId`, `customerId`, `totalAmount`, `currency`, `items[].type`,
  `reason`; loyalty `bookingId`, `customerId`, `totalAmount` (points = whole units of the total); itinerary
  everything except `quantity` (`startDate`/`endDate` become the trip item's `startsAt`/`endsAt`); flights,
  hotels and cars `bookingId` (they release every active hold placed with it).

### `payment.refunded`

- producer: payments (after a successful refund), key = booking id.
- consumers: notifications, booking.
- payload: `{"eventId", "refundId", "chargeId", "bookingId", "customerId", "amount", "currency", "reason", "refundedAt"}`.
- booking matches `bookingId` (else `chargeId`): a refund of a confirmed booking cancels it (and publishes
  `booking.cancelled`); for a cancelled booking it records the refund id. notifications uses `bookingId`,
  `customerId`, `amount`, `currency`.

### `loyalty.points-changed`

- producer: loyalty (after the change is committed), key = customer id.
- consumer: notifications.
- payload: `{"eventId", "customerId", "reason": "EARN" | "REDEEM" | "REVERSAL", "delta" (signed), "balance", "lifetimePoints", "tier", "previousTier", "bookingId", "reference", "occurredAt"}`.
- notifications uses `customerId`, `reason`, `delta`, `balance`, `tier`, `previousTier`.
