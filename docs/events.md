# Event contracts

Every service talks to the others only through Kafka events (the HTTP exceptions are listed under [HTTP APIs](#http-apis)). This file is the single reference for the topics, who publishes and consumes them, and the JSON each message carries. When a service changes an event, update this file in the same change.

Status: **implemented** means the code exists today. **planned** means the contract is agreed but not built yet.

## Conventions

Every event is a JSON object with these envelope fields:

| Field | Type | Meaning |
|---|---|---|
| `eventId` | UUID | Unique id of this event. Consumers use it for idempotency. A republish of the same event keeps the same `eventId`. |
| `aggregateId` | UUID | Id of the aggregate that raised the event. Also the Kafka message key. |
| `occurredAt` | ISO 8601 timestamp | When it happened. |
| `version` | integer | Schema version. Additive changes (new optional fields) keep the version. |

Rules that apply to every service:

- **Key:** the Kafka message key is the `aggregateId`, so events for one aggregate stay ordered inside a partition.
- **Which id identifies the order:** Orders events use the order id as `aggregateId`. Payments and Inventory events use their own aggregate id (payment id, reservation id) and carry the order id in a separate `orderId` field. Consumers must read `orderId` for those.
- **Publishing:** save to the database first, publish second. A failed publish goes to the service's dead-letter table and a retry worker redelivers it, so delivery is at-least-once.
- **Consuming:** consumers are idempotent by `eventId`, commit the offset only after the database save, and retry with exponential backoff.
- **Startup:** a service must start without Kafka being reachable.
- **Topics:** auto-creation is off. Topics are created by `kafka-init` in `docker-compose.yml` (3 partitions, replication factor 1 locally).

## Topics

| Topic | Published by | Consumed by | Status |
|---|---|---|---|
| `orders.order-placed` | Orders | Payments, Inventory, Notifications | implemented |
| `orders.order-confirmed` | Orders | Notifications | implemented |
| `orders.order-cancelled` | Orders | Payments, Inventory, Notifications, AI | implemented (AI consumer planned) |
| `payments.payment-processed` | Payments | Orders | implemented |
| `payments.payment-failed` | Payments | Orders, AI | implemented (AI consumer planned) |
| `payments.payment-refunded` | Payments | Notifications | implemented |
| `inventory.stock-reserved` | Inventory | Orders | implemented |
| `inventory.stock-rejected` | Inventory | Orders, AI | implemented (AI consumer planned) |
| `inventory.stock-released` | Inventory | Notifications (optional) | implemented (published), planned (consumer) |
| `identity.user-registered` | Identity | Orders | implemented |
| `ai.order-triage-completed` | AI | none yet | planned |

## Orders events

### `orders.order-placed`

Published after the order is saved. `aggregateId` is the order id.

| Field | Type | Notes |
|---|---|---|
| `customerId` | UUID | The customer who placed the order. |
| `items` | array | Consolidated line items, see below. |
| `totalAmount` | number | Sum of all item subtotals. |

Item: `{ "productId": string, "quantity": integer, "unitPrice": number }`.

Notifications uses `customerId` and `totalAmount` (read as an exact decimal) to record the "order
received" notification, and remembers both per order so it can address the later refund
notification, whose event has no `customerId`. It does not read `items`.

### `orders.order-confirmed`

Published after a pending order is confirmed: when both its payment is processed and its stock is reserved (see [Order saga](#order-saga)), or when an operator confirms it manually. `aggregateId` is the order id.

| Field | Type | Notes |
|---|---|---|
| `customerId` | UUID | |

### `orders.order-cancelled`

Published after a pending order is cancelled. `aggregateId` is the order id. Only `PENDING` orders can be cancelled.

| Field | Type | Notes |
|---|---|---|
| `customerId` | UUID | |
| `reason` | string, optional | Present when the cancellation came from an outcome: `payment failed: <reason>` or `stock rejected: <reason>` (just `payment failed` / `stock rejected` when the source reason is empty). Omitted for a cancellation requested through the Orders API. |

This event is the compensation trigger. Payments refunds a processed payment for the order, and Inventory releases a reserved stock. Both ignore the event when there is nothing to undo.

Notifications records an "order cancelled" notification for `customerId` and shows `reason` in the
message when present (trimmed, on one line, at most 500 characters); without a reason the message
is generic. A `reason` that is not a string or `null` makes the message invalid. Notifications
also records an "order confirmed" notification for every `orders.order-confirmed` event. Neither
event needs `orders.order-placed` to have been received first.

## Payments events

`aggregateId` is the payment id. The order is identified by `orderId`.

### `payments.payment-processed`

| Field | Type | Notes |
|---|---|---|
| `orderId` | UUID | |
| `amount` | decimal | Amount charged. |
| `currency` | string | ISO 4217. |
| `processedAt` | timestamp | |

### `payments.payment-failed`

| Field | Type | Notes |
|---|---|---|
| `orderId` | UUID | |
| `reason` | string | Business reason (for example the amount exceeds the threshold). |
| `failedAt` | timestamp | |

### `payments.payment-refunded`

Published after a Processed payment is refunded because its order was cancelled.

| Field | Type | Notes |
|---|---|---|
| `orderId` | UUID | |
| `amount` | decimal | The full amount of the payment. |
| `currency` | string | ISO 4217. |
| `refundedAt` | timestamp | |

Notifications records a "payment refunded" notification with the amount and currency. The event
has no `customerId`, so Notifications finds the customer through the order context it recorded
from `orders.order-placed` (by `orderId`, never `aggregateId`). If that context is missing, the
refund is retried and then dead-lettered; it is never sent without a customer.

## Inventory events

`aggregateId` is the reservation id. The order is identified by `orderId`.

Inventory consolidates the order's lines first (lines for the same `productId` are summed), so
`quantity` and `requested` are consolidated totals. They are JSON integers that can exceed the
32-bit range; read them as 64-bit integers.

### `inventory.stock-reserved`

All items of the order were reserved atomically.

| Field | Type | Notes |
|---|---|---|
| `orderId` | UUID | |
| `items` | array | `{ "productId": string, "quantity": integer }`, one per product, sorted by `productId` |
| `reservedAt` | timestamp | |

### `inventory.stock-rejected`

At least one item could not be reserved, and nothing was reserved.

| Field | Type | Notes |
|---|---|---|
| `orderId` | UUID | |
| `reason` | string | Exactly one of `insufficient stock`, `unknown product`, `unknown product and insufficient stock` (both kinds of failure in the same order). |
| `items` | array | Only the items that failed, sorted by `productId`: `{ "productId": string, "requested": integer, "available": integer }`. `available` is `0` for an unknown product. |
| `rejectedAt` | timestamp | |

### `inventory.stock-released`

A reservation was released because its order was cancelled. Inventory publishes it only when stock
was actually given back: cancelling a rejected or already released order publishes nothing.

| Field | Type | Notes |
|---|---|---|
| `orderId` | UUID | |
| `items` | array | The consolidated reserved quantities, one per product, sorted by `productId`: `{ "productId": string, "quantity": integer }` |
| `releasedAt` | timestamp | |

## Identity events

### `identity.user-registered`

Published after a customer account is saved on Identity: by registration (`POST /auth/register`) or
when an admin creates a customer (`POST /users` with `["CUSTOMER"]`, US-09), or when an admin first
grants `CUSTOMER` to a user without `customerId` (`PUT /users/{id}/roles`, US-10); the payload is
the same in every case. `aggregateId` is the user id. Only a new customer identity raises it: admins
(from the startup seed or created through `POST /users`) raise nothing, and re-granting `CUSTOMER`
reuses the existing `customerId` without a new event.
A failed publish is dead-lettered by Identity and redelivered with the same `eventId`.
Redelivery (Identity's outbound retry worker, US-08) sends the stored key and payload unchanged
(field order may differ), so delivery is at-least-once: consumers MUST deduplicate on `eventId`.
The schema does not change.

| Field | Type | Notes |
|---|---|---|
| `customerId` | UUID | New customer id, different from the user id (`aggregateId`). |
| `email` | string | Normalized: trimmed, lowercase. |
| `name` | string | Trimmed, 1 to 100 characters. |

No other fields (besides the envelope). Orders uses it to create the customer record. Source of
truth: [`ecommerce-identity`](../../ecommerce-identity/README.md).

## AI events

### `ai.order-triage-completed`

Published by the triage worker of [`ecommerce-ai`](../../ecommerce-ai/README.md) after it has
explained why an order failed. **`aggregateId` is the order id** (like Orders events, unlike
Payments and Inventory events), and it is the Kafka message key.

The worker consumes `orders.order-cancelled`, `payments.payment-failed` and
`inventory.stock-rejected` (consumer group `ai-triage`) and groups them by order into one case.
Once no new event has arrived for the order for a few seconds, it publishes **one result per
order**: a failed order and the cancellation it causes give a single result, and events that
arrive after it do not produce another. The result has its own new `eventId`; a republish of it
keeps that `eventId`. The result and its outgoing event are saved in one transaction (a
transactional outbox) and published afterwards; a failed publish stays in the outbox and is
retried with backoff, unchanged and with the same `eventId`, so delivery is at-least-once.
`modelId` is `null` only when `source` is `FALLBACK_TEMPLATE`.

| Field | Type | Notes |
|---|---|---|
| `orderId` | UUID | The order; equal to `aggregateId`. |
| `cause` | string | One of the causes below. |
| `explanation` | string | Plain text for an operator, 1 to 1000 characters. Ids only: no names, emails or other personal data. |
| `suggestedAction` | string | One of the actions below. Advice for a human; the AI never carries it out. |
| `confidence` | number | From 0 to 1. |
| `promptVersion` | string | Version of the prompt that produced the result, for example `triage.v1`. |
| `modelId` | string or `null` | The LLM model id when `source` is `LLM`; `null` when `source` is `FALLBACK_TEMPLATE` (no model was called). |
| `source` | string | `LLM` (a model produced the result) or `FALLBACK_TEMPLATE` (the deterministic template did: no model configured, budget spent, LLM error or invalid LLM output). |

`cause`:

| Value | When |
|---|---|
| `PAYMENT_FAILED` | `payments.payment-failed`, or a cancellation whose `reason` starts with `payment failed` |
| `INSUFFICIENT_STOCK` | `inventory.stock-rejected` with `reason` `insufficient stock`, or the matching cancellation |
| `UNKNOWN_PRODUCT` | `inventory.stock-rejected` with `reason` `unknown product` or `unknown product and insufficient stock`, or the matching cancellation |
| `CANCELLATION_REQUESTED` | `orders.order-cancelled` without `reason` (requested through the Orders API) |
| `UNKNOWN` | None of the above can be established from the event |

`suggestedAction`:

| Value | Meaning |
|---|---|
| `CONTACT_CUSTOMER` | Tell the customer what happened and how to order again (for example with a payment that passes) |
| `RESTOCK` | Replenish the products that were short |
| `FIX_CATALOG` | The order referenced a product the catalog does not know |
| `REVIEW` | A person should investigate |
| `NONE` | Nothing to do (for example a cancellation the customer asked for) |

Adding a `cause`, `suggestedAction` or `source` value is a schema change: it bumps `version`.

**Advisory only.** The result is information for people. No service may move money or change
state because of it: no refund, cancellation, confirmation, stock change or notification is
triggered by this event, and no consumer may treat `suggestedAction` as a command. A consumer may
only store or display it.

```json
{
  "eventId": "6f1c…", "aggregateId": "<orderId>", "occurredAt": "2026-11-23T20:00:00.000Z", "version": 1,
  "orderId": "<orderId>", "cause": "INSUFFICIENT_STOCK",
  "explanation": "Stock for product SKU-002 was short by 3 units, so nothing was reserved and the order was cancelled.",
  "suggestedAction": "RESTOCK", "confidence": 0.92, "promptVersion": "triage.v1", "modelId": "claude-haiku-5-5",
  "source": "LLM"
}
```

## Order saga

```
Orders ── OrderPlaced ──┬─► Payments  ── PaymentProcessed / PaymentFailed ──┐
                        └─► Inventory ── StockReserved / StockRejected ─────┤
                                                                            ▼
                                                           Orders waits for both outcomes
                                                    both succeeded  → Confirmed (OrderConfirmed)
                                                    any failed      → Cancelled (OrderCancelled)
                                                                            │
                                          ┌─────────────────────────────────┘
                                          ▼
                       Payments refunds a Processed payment (PaymentRefunded)
                       Inventory releases a Reserved stock   (StockReleased)

Notifications listens alongside the saga and never takes part in it (it publishes nothing):
  OrderPlaced     → ORDER_RECEIVED      OrderCancelled  → ORDER_CANCELLED
  OrderConfirmed  → ORDER_CONFIRMED     PaymentRefunded → PAYMENT_REFUNDED

AI (planned) listens to the failures and explains them, without taking part in the saga:
  PaymentFailed / StockRejected / OrderCancelled → ai.order-triage-completed
```

Notifications (implemented) consumes `orders.order-placed`, `orders.order-confirmed`,
`orders.order-cancelled` and `payments.payment-refunded` in the consumer group
`notifications-service` and records one notification per event (idempotent by `eventId`). A
confirmed order therefore produces `ORDER_RECEIVED` and `ORDER_CONFIRMED`; a cancelled order
produces `ORDER_RECEIVED` and `ORDER_CANCELLED`, plus `PAYMENT_REFUNDED` when its payment had been
processed and is refunded. It does not consume `inventory.stock-released`.

How Orders joins the two outcomes (Orders US-09):

- The outcomes can arrive in either order. The first positive one is recorded and the order stays
  pending; the order is confirmed when the second positive one arrives.
- The first negative outcome cancels the order at once, without waiting for the other one.
- An outcome for an order that is no longer pending is ignored (and logged). A `PaymentProcessed`
  for an order that is already cancelled is logged as a warning, because that payment needs the
  refund that `OrderCancelled` triggers.
- A second outcome on the same side that contradicts the first (a failure after a processed
  payment, a rejection after a reserved stock) is ignored with a warning: the first one wins.

Cancellation before placement: the two Orders topics are separate, so Inventory can receive
`OrderCancelled` before `OrderPlaced` for the same order. Inventory then records the cancellation and
ignores the later `OrderPlaced` (nothing is reserved and nothing is published for it), so stock is
never held for an order that is already cancelled.

## HTTP APIs

Kafka events remain the **only** service-to-service communication for business data: no service
calls another's API to coordinate the saga. There are two documented exceptions:

1. **Authentication.** Orders, Notifications and AI fetch Identity's public keys
   (`GET /.well-known/jwks.json`) to verify access tokens locally, lazily on the first
   authenticated request and cached, never per request.
2. **AI as a client (planned).** `ecommerce-ai` calls the platform APIs through the gateway
   (`http://gateway:8090/api/...` in the compose network) **as a client on behalf of the caller,
   with the caller's own access token**, exactly as a browser would. It never uses a service
   account or an admin token, so it can see and do only what the caller can. Its tools are
   limited to an allowlist of documented endpoints (the read endpoints plus
   `POST /orders/{orderId}/cancel`, which needs the caller's explicit approval). The triage worker
   has no caller and calls no API: it works from event payloads only. See the ecommerce-ai
   constitution and its ADR 0001.

The HTTP APIs exist for clients (a browser frontend, curl, Postman, the AI assistant), not for
service-to-service coordination.
Besides the Orders API (REST to place, cancel and confirm orders; GraphQL read model), they are:

| API | Base URL (local) | Purpose | Status |
|---|---|---|---|
| Inventory products API | `http://localhost:8081` | Read-only catalog with available stock: `GET /products`, `GET /products/{id}`. Contract in [`ecommerce-inventory`](../../ecommerce-inventory/README.md); Swagger UI at `/swagger-ui.html`. | implemented |
| Notifications read API | `http://localhost:8000` | Read-only access to recorded notifications, see [below](#notifications-read-api). | implemented |

Both read their service's own database only. All three APIs allow browser calls from the origins
in `CORS_ALLOWED_ORIGINS` (see [operations](operations.md#cors)).

## Notifications read API

Notifications publishes no events. What it recorded is read over a read-only HTTP API (port 8000;
requires an Identity access token: a `CUSTOMER` sees only their own notifications, an `ADMIN` sees
all; 401 without a valid token, 503 while Identity's keys were never fetched; other methods answer
405). OpenAPI at
`/openapi.json`, interactive docs at `/docs`. Source of truth:
[`ecommerce-notifications`](../../ecommerce-notifications/README.md).

| Endpoint | Purpose | Status |
|---|---|---|
| `GET /notifications` | List notifications, newest first, filtered and paged. | implemented |
| `GET /notifications/{id}` | One notification; 404 when no notification has this id. | implemented |
| `GET /health/live`, `GET /health/ready` | Liveness; readiness (200 when MongoDB answers, 503 otherwise; reports the Kafka consumer state without failing on it). | implemented |

### `GET /notifications`

| Query parameter | Type | Default | Rule |
|---|---|---|---|
| `customerId` | UUID | | optional filter |
| `orderId` | UUID | | optional filter |
| `type` | notification type (see below) | | optional filter |
| `limit` | integer | 20 | 1 to 100 |
| `offset` | integer | 0 | 0 or more |

Filters combine with AND. Items are ordered newest first: `createdAt` descending, then `id`
descending, so paging an unchanged data set never skips or repeats one. Response:

```json
{
  "items": [ { "id": "…", "customerId": "…", "orderId": "…", "type": "ORDER_CONFIRMED", "…": "…" } ],
  "total": 1,
  "limit": 20,
  "offset": 0
}
```

`total` is the exact number of matching notifications across all pages; `limit` and `offset` are
the values applied.

### `GET /notifications/{id}`

Returns one notification (the same shape as an `items` element). An unknown id answers 404 with
`{"detail": "notification <id> not found"}`.

Errors use FastAPI's standard body: 422 for an unknown `type`, an out-of-range or non-integer
`limit` / `offset`, or a malformed UUID; 503 `{"detail": "database unavailable"}` when MongoDB is
unreachable (never reported as an empty result).

### Notification fields

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Notification id. |
| `customerId` | UUID | The customer it is for. |
| `orderId` | UUID | The order it is about. |
| `type` | string | One of the types below. |
| `channel` | string | Always `email` (sending is simulated: stored and logged, no real provider). |
| `message` | string | Text for the customer. |
| `status` | string | Always `SENT`. |
| `createdAt` | ISO 8601 timestamp, UTC | When it was recorded. |
| `sourceEventId` | UUID | `eventId` of the event that produced it; unique, so a redelivered event adds nothing. |

### Notification types

| Type | Produced by | Message | Status |
|---|---|---|---|
| `ORDER_RECEIVED` | `orders.order-placed` | `Your order <orderId> for <totalAmount> was received.` | implemented |
| `ORDER_CONFIRMED` | `orders.order-confirmed` | `Your order <orderId> was confirmed.` | implemented |
| `ORDER_CANCELLED` | `orders.order-cancelled` | `Your order <orderId> was cancelled: <reason>.`, or `Your order <orderId> was cancelled.` without a reason | implemented |
| `PAYMENT_REFUNDED` | `payments.payment-refunded` | `Your payment of <amount> <currency> for order <orderId> was refunded.` (customer from the order's `orders.order-placed`) | implemented |
