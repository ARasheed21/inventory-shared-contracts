# Push Notification Contract

Messages that reach a customer's phone while the app is closed. They go through Firebase Cloud Messaging (FCM) and are
outside the OpenAPI document. This file is the authoritative contract for them. The calls to register a phone are in
`api/openapi.yaml`, under `/devices/current`.

## Registering a phone

1. Ask the customer for permission to show notifications.
2. Send the **Firebase installation id** with `PUT /devices/current`. A registration token does not work.
3. Send it again after every login, and whenever Firebase reports a new one. Sending the same id again changes nothing.
4. `DELETE /devices/current` stops the messages while the customer stays logged in. A logout stops them by itself.

A phone belongs to the login that registered it last, and a login has one phone. A 401 means that the token is too old
or the login has ended: refresh and try once more.

## Messages

| `type` | Sent when | Title | Text | No longer delivered after |
|---|---|---|---|---|
| `PAYMENT_REMINDER` | an unpaid order has 5 minutes or less left, once | Your order is waiting for payment | Pay soon to keep your items. | the end of the reservation |
| `ORDER_SHIPPED` | the order was shipped | Your order is on its way | Tap to see the order. | 3 days, or when it is delivered |
| `ORDER_DELIVERED` | the order was delivered | Your order was delivered | Tap to see the order. | 3 days |

Every message has a title and a text, which Android shows by itself while the app is closed, and this data:

```json
{ "type": "ORDER_SHIPPED", "orderId": "<order id>" }
```

- Tapping a message opens the order `orderId`. The app loads it with `GET /orders/{id}`, because the message can be old.
- Treat an unknown `type` like the others: show it and open its order. New types can be added at any time.
- Messages never contain names, products, prices or addresses.
- A message can arrive twice. The Android notification has the order id as its `tag`, so a newer message about an order
  replaces the older one.

## Android

Messages use the notification channel **`order_updates`**. The app creates it before it registers the phone.
