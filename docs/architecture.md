# E-commerce platform architecture

The platform is one gateway in front of six backend services and a React app, joined by Kafka events. `docker compose --profile apps` builds and runs all of them; the full order flow needs Orders, Payments and Inventory together.

## At a glance

```mermaid
flowchart LR
  web["Web app<br/>React, Vite"] --> gw["Gateway<br/>Traefik :8090"]
  gw --> identity["Identity<br/>NestJS"]
  gw --> orders["Orders<br/>NestJS"]
  gw --> inventory["Inventory<br/>Java, Spring"]
  gw --> notifications["Notifications<br/>FastAPI, MongoDB"]
  gw --> ai["AI service<br/>FastAPI, LangGraph"]
  orders <--> kafka(("Kafka"))
  payments["Payments<br/>.NET"] <--> kafka
  inventory <--> kafka
  ai <--> kafka
  kafka --> notifications
  identity -. "signing keys (JWKS)" .-> orders & notifications & ai
```

The browser reaches every HTTP service through the gateway. Orders, Payments, Inventory, Notifications and the AI service exchange events over Kafka. Identity issues the tokens the other services verify, and the AI service's MCP endpoint is not exposed through the gateway.

## Services

Each service owns its data and talks to the others only through Kafka events. The two HTTP exceptions are documented in `events.md`: services fetch Identity's signing keys (JWKS) to verify tokens, and the AI service calls the platform APIs through the gateway with the caller's own token. The browser reaches everything through one gateway.

| Service | Stack | Responsibility |
|---|---|---|
| Gateway | Traefik, port 8090 | Single origin for the app and the APIs; strips the gateway prefix per route (for example `/api/identity/auth/...` to `/auth/...`); the AI service's `/mcp` is not exposed |
| Identity | NestJS | Registration and sign-in; issues RS256 JWTs and publishes the signing keys (JWKS); roles CUSTOMER and ADMIN |
| Orders | NestJS | Creates and tracks orders (REST and GraphQL); order status moves from PENDING to CONFIRMED or CANCELLED |
| Payments | .NET | Reacts to orders through events; no HTTP API |
| Inventory | Java, Spring | Product catalog and stock; reserves stock or rejects it |
| Notifications | Python, FastAPI, MongoDB | Stores and serves customer notifications created from events |
| AI | Python, FastAPI, LangGraph, FastMCP, PostgreSQL | MCP server over the platform APIs, a triage worker that explains failed orders, and a chat assistant with human approval for changes |
| Web | React, Vite, TypeScript | Storefront, order tracking, notifications, assistant, admin area |

## Order flow

```mermaid
flowchart LR
  start(["Order placed"]) --> pending["PENDING"]
  pending -->|"payment and stock both approve"| confirmed["CONFIRMED"]
  pending -->|"payment failed, stock rejected,<br/>or approved customer cancellation"| cancelled["CANCELLED"]
  cancelled --> triage["AI triage explains the cause"]
  triage --> notify["Notifications tells the customer"]
```

Orders stores each order as PENDING and waits. When Payments and Inventory both approve, the order becomes CONFIRMED. A failed payment, a rejected stock reservation or an approved customer cancellation makes it CANCELLED, and the AI triage worker then explains the cause so Notifications can tell the customer.

## Events

Kafka carries the order outcome between services. The platform's `events.md` is the source of truth for every topic and payload; these are the ones the AI layer uses.

| Topic | Produced by | Consumed by | Content |
|---|---|---|---|
| `orders.order-cancelled` | Orders | AI triage worker | Order id, customer id, optional reason |
| `payments.payment-failed` | Payments | AI triage worker | Payment id and the order id to use |
| `inventory.stock-rejected` | Inventory | AI triage worker | Reservation id and the order id to use |
| `ai.order-triage-completed` | AI | Notifications | Order id, cause, explanation, suggested action, confidence, prompt version, model id |

Every event carries an event id, an occurrence time, an aggregate id and a version. The triage cause is one of PAYMENT_FAILED, INSUFFICIENT_STOCK, UNKNOWN_PRODUCT, CANCELLATION_REQUESTED or UNKNOWN.

The AI service is described in more detail in the `ecommerce-ai` repository: `docs/architecture.md`.

## Cross-cutting rules

- **Security.** Identity signs RS256 tokens and the services verify them against its published keys. The AI layer calls the platform with the caller's own token, never a service account, so it can see and do no more than the user. Its tools are read-only by default; a change such as cancelling an order needs an approval bound to that exact action, valid once and for a short time. The web app keeps the token in memory, and its role checks are a convenience, since each service enforces access itself.
- **Observability.** The AI service emits OpenTelemetry traces through an attribute allowlist, so no message text, ids or tokens leave it. Admins read usage, cost, latency and guardrail counts from its usage summary.
- **Quality gates.** AI changes pass an eval suite in two tiers: a deterministic one on every pull request and a real-model one through the verdict framework, which fails below 90% pass rate, on any safety-critical failure, or on a drop of more than 5 points. The web app adds accessibility checks, Lighthouse and bundle budgets, and a nightly end-to-end run against the real stack.
- **Delivery.** Every repository has its own constitution and follows the same cycle: Spec Kit specification, plan and tasks, one branch per story, Conventional Commits, and architecture decision records. Docker Compose runs the whole platform with pinned image versions.

## Building less

The services are joined only by documented contracts, so each one can be real, faked or left out. Four ways to run the architecture, from nothing built to everything built:

| Option | What exists | What runs | Effort |
|---|---|---|---|
| Design only | This document, the diagrams, the API docs and `events.md` | Nothing | Writing only |
| Stubbed platform | One small HTTP server that fakes Orders, Inventory, Notifications and the Identity signing keys with fixed data | The web app and the AI service, unchanged | Small; the AI repository's eval stub already does this |
| Vertical slice | Identity, Orders, Inventory and the web app | Sign-in, catalog, checkout and order tracking; an admin confirms orders because Payments is absent; the AI worker only sees order cancellations | Moderate |
| Full platform | All six services, Kafka and the web app | The complete order flow, including payment failures and AI explanations | Large |

The stubbed platform is the cheapest way to show the whole architecture working, because the web app and AI service cannot tell a stub from a real service. The vertical slice is the cheapest option that needs no stub. Every option keeps the same gateway, tokens and contracts, so a faked service can be replaced by a real one later without changing its callers.
