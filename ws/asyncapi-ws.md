# WebSocket / STOMP Contract

Real-time updates are delivered over **STOMP**, over SockJS or a plain WebSocket, and are intentionally outside the
OpenAPI document (`openapi.yaml`). This file is the authoritative contract for that channel.

## Endpoint

```
ws(s)://<host>/api/ws            (SockJS; clients may also connect directly under /api/ws/<server>...)
```

- Browser/web: `stompjs` + `sockjs-client`, or `stompjs` alone over a plain WebSocket at `/api/ws/websocket`
- Flutter/Dart: `stomp_dart_client`

## CONNECT (authentication)

The STOMP CONNECT frame MUST carry the access token as a raw header:

```
CONNECT
accept-version:1.2
host:<host>
Authorization:Bearer <accessToken>

\0
```

The token must be an unexpired **access** token. Refresh tokens are refused. Without a valid access
token the server answers with an `ERROR` frame and closes the connection.

The server sends heartbeats and asks for none (`heart-beat:4000,0`). A client that connects with `heart-beat:0,10000`
hears something at least every 14 seconds, so a silence of 20 seconds means that the connection is lost. In general, a
heartbeat comes up to 4 seconds later than the client asked for.

## Destinations a client subscribes to

| Destination | Audience | Purpose |
|---|---|---|
| `/user/queue/orders` | authenticated user (private) | reservation expiry and payment failure for this user's orders |
| `/topic/orders/{orderId}` | the order's owner, and WAREHOUSE/ADMIN | payment, cancellation, shipping and delivery of one order |
| `/topic/orders` | WAREHOUSE/ADMIN | the same messages as above for every order, and new and expired orders |

Anything else is refused, including wildcards such as `/topic/orders/*`. A refused subscription gets an
`ERROR` frame and the connection closes.

Clients only receive. A `SEND` frame to any destination is refused in the same way.

## Server-pushed message payloads (JSON)

All messages are JSON objects with at least `orderId` and `status`.

| `status` value | When sent | Destination | Extra fields |
|---|---|---|---|
| `PENDING` | a customer places the order | `/topic/orders` | – |
| `PAID` | the order is paid | `/topic/orders/{orderId}`, `/topic/orders` | – |
| `CANCELLED` | the owner or an admin cancels the order | `/topic/orders/{orderId}`, `/topic/orders` | – |
| `CANCELLED` | timeout job cancels an expired pending order | `/topic/orders` | – |
| `SHIPPED` | warehouse ships the order | `/topic/orders/{orderId}`, `/topic/orders` | – |
| `DELIVERED` | warehouse marks delivery | `/topic/orders/{orderId}`, `/topic/orders` | – |
| `RESERVATION_EXPIRED` | timeout job cancels an expired pending order | `/user/queue/orders` | – |
| `PAYMENT_FAILED` | payment attempt fails (expired reservation or invalid state) | `/user/queue/orders` | `reason` (string) |
| `USER_UPDATE`, `TEST_UPDATE` | admin notify endpoints (testing only) | `USER_UPDATE`: the queue; `TEST_UPDATE`: both topics | – |

Order messages are sent after the change is saved, so a re-fetch shows the new status. When an order was
not paid in time, its owner gets `RESERVATION_EXPIRED` on the private queue and the staff get `CANCELLED`. Nothing is
sent to `/topic/orders/{orderId}` then.

Example:

```json
{ "orderId": "3f2a...", "status": "PAYMENT_FAILED", "reason": "Reservation expired for order: 3f2a..." }
```

## Client-side guidance

1. Subscribe immediately after CONNECT (before triggering actions) to avoid missing pushes.
2. Treat pushes as hints: after receiving one, re-fetch the affected resource via REST
   (`GET /api/orders/{id}`) to render authoritative data including
   `reservationSecondsRemaining`. Warehouse staff re-fetch `GET /api/fulfillment/orders` instead, because
   `GET /api/orders/{id}` answers only the owner and admins.
   There is no answer to a subscription, and nothing is sent again after a lost connection. So fetch once more after
   every CONNECT.
3. Reconnect with backoff on socket close; re-send the CONNECT auth header each time.
4. Tokens expire (default 900s). When a connection is refused with an `ERROR` frame, refresh via
   `POST /auth/refresh` and reconnect with the new access token.

## Reference implementation

`src/test/java/com/example/inventory/web/WebSocketIntegrationTest.java` demonstrates the full
flow (login → CONNECT → SUBSCRIBE → receive push) against the running application.
