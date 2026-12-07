# ecommerce platform

[![CI](https://github.com/JNFernandes/ecommerce-infra/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/JNFernandes/ecommerce-infra/actions/workflows/ci.yml)
[![Security](https://github.com/JNFernandes/ecommerce-infra/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/JNFernandes/ecommerce-infra/actions/workflows/security.yml)
[![E2E (real stack)](https://github.com/JNFernandes/ecommerce-web/actions/workflows/e2e-stack.yml/badge.svg)](https://github.com/JNFernandes/ecommerce-web/actions/workflows/e2e-stack.yml)

A polyglot, event-driven e-commerce platform (NestJS, .NET, Spring Boot, FastAPI, React) whose
services coordinate only through Kafka, with an AI layer that explains failed orders and runs a
customer assistant.

![Demo: sign in, buy a product, watch the order confirm, cancel an order through the assistant, open AI usage as an administrator](docs/media/demo.gif)

This repository is the front door: the Docker Compose stack, the Traefik gateway and the
[event contracts](docs/events.md). The full runbook is in [docs/operations.md](docs/operations.md).

## Architecture

![Platform architecture](docs/platform-architecture.svg)

```mermaid
flowchart LR
  subgraph aisvc ["ai service"]
    ai["ai: chat, triage"]
    mcp["MCP server /mcp<br/>internal only, not routed by the gateway"]
  end
  browser([Browser]) -->|"http://localhost:8090"| gw["gateway (Traefik)"]
  gw -->|"/"| web["web"]
  gw -->|"/api/identity"| identity
  gw -->|"/api/orders, /api/graphql"| orders
  gw -->|"/api/inventory"| inventory
  gw -->|"/api/notifications"| notifications
  gw -->|"/api/ai/health, chat, usage"| ai

  ai -->|"tool calls with the caller's JWT"| gw

  subgraph kafka ["Kafka topics"]
    placed["orders.order-placed"]
    confirmed["orders.order-confirmed"]
    cancelled["orders.order-cancelled"]
    processed["payments.payment-processed"]
    pfailed["payments.payment-failed"]
    refunded["payments.payment-refunded"]
    reserved["inventory.stock-reserved"]
    rejected["inventory.stock-rejected"]
    released["inventory.stock-released"]
    registered["identity.user-registered"]
    triage["ai.order-triage-completed"]
  end

  orders --> placed --> payments & inventory & notifications
  orders --> confirmed --> notifications
  orders --> cancelled --> payments & inventory & notifications & ai
  payments --> processed --> orders
  payments --> pfailed --> orders & ai
  payments --> refunded --> notifications
  inventory --> reserved --> orders
  inventory --> rejected --> orders & ai
  inventory --> released
  identity --> registered --> orders
  ai --> triage --> notifications

  identity --- pgid[("postgres-identity")]
  orders --- pgo[("postgres-orders")]
  orders --- mongo[("mongo<br/>orders_read, notifications")]
  payments --- pgp[("postgres-payments")]
  inventory --- pgi[("postgres-inventory")]
  notifications --- mongo
  ai --- pgai[("postgres-ai")]
```

No service calls another service's API to coordinate. The two exceptions are documented in
[docs/events.md](docs/events.md#http-apis): services fetch Identity's JWKS to verify tokens, and
the AI layer calls the APIs through the gateway as a client, with the caller's own token.

## Services

| Service | Repository | Language and framework | Responsibility | Port (internal) | Database |
|---|---|---|---|---|---|
| gateway | this repository, [`gateway/`](gateway) | Traefik v3 | Single entry for the app and the APIs: routing, rate limits, CORS, security headers | 8090 (published) | none |
| web | [ecommerce-web](https://github.com/JNFernandes/ecommerce-web) | TypeScript, React, Vite, nginx | Storefront, order tracking, assistant, read-only admin | 8080 | none |
| identity | [ecommerce-identity](https://github.com/JNFernandes/ecommerce-identity) | TypeScript, NestJS, TypeORM | Users, credentials, sessions; issues RS256 JWTs, serves the JWKS | 3001 | PostgreSQL `identity` |
| orders | [ecommerce-orders](https://github.com/JNFernandes/ecommerce-orders) | TypeScript, NestJS, TypeORM | Places, confirms and cancels orders; joins the payment and stock outcomes; GraphQL read model | 3000 | PostgreSQL `orders`, MongoDB `orders_read` |
| payments | [ecommerce-payments](https://github.com/JNFernandes/ecommerce-payments) | C#, .NET 10 worker, EF Core | Charges placed orders (fails above 10 000.00), refunds cancelled ones | none (Kafka only) | PostgreSQL `payments` |
| inventory | [ecommerce-inventory](https://github.com/JNFernandes/ecommerce-inventory) | Java 21, Spring Boot, Flyway | Reserves and releases stock; read-only product catalog | 8081 | PostgreSQL `inventory` |
| notifications | [ecommerce-notifications](https://github.com/JNFernandes/ecommerce-notifications) | Python 3.12, FastAPI | Records one notification per order event (sending is simulated); read-only API | 8000 | MongoDB `notifications` |
| ai | [ecommerce-ai](https://github.com/JNFernandes/ecommerce-ai) | Python 3.12, FastAPI, LangGraph | Order triage, chat assistant with approvals, MCP tools, usage and cost | 8002 | PostgreSQL `ecommerce_ai` |
| verdict | [verdict](https://github.com/JNFernandes/verdict) | Python | Agent evaluation framework that gates ecommerce-ai releases (not part of the stack) | none | none |

## The order saga

1. A customer places an order: Orders saves it `PENDING` and publishes `orders.order-placed`.
2. Payments charges it (`payments.payment-processed` or `payments.payment-failed`).
3. In parallel, Inventory reserves every line or none (`inventory.stock-reserved` or `inventory.stock-rejected`).
4. When both outcomes succeed, Orders confirms the order (`orders.order-confirmed`).
5. On the first failure it cancels the order with a reason (`orders.order-cancelled`).
6. The cancellation compensates: Payments refunds (`payments.payment-refunded`), Inventory releases (`inventory.stock-released`).
7. The AI triage worker groups the failure events per order and publishes one advisory explanation (`ai.order-triage-completed`).
8. Notifications records a notification for each step, including the explanation, for the customer to read.

Payloads, ordering rules and the full saga: [docs/events.md](docs/events.md#order-saga).

## Quick start

**Prerequisites:** Docker with Compose v2, Node.js 20+ (once, for the Identity signing key), and
every repository cloned side by side:

```bash
mkdir ecommerce-project && cd ecommerce-project
for r in infra web identity orders payments inventory notifications ai; do
  git clone https://github.com/JNFernandes/ecommerce-$r.git
done
(cd ecommerce-identity && npm ci && npm run keys:generate)   # once: writes keys/, git-ignored
cd ecommerce-infra
```

**Start everything** (builds every service from its sibling repository):

```bash
docker compose --profile apps up -d --build
docker compose --profile apps ps    # wait until the services report healthy
```

To seed the administrator, set `ADMIN_EMAIL` and `ADMIN_PASSWORD` in your shell before `up`
([Identity admin](docs/operations.md#identity-admin)); there is no default password. Without
`ANTHROPIC_API_KEY` the AI layer uses its deterministic fallbacks
([AI service](docs/operations.md#ai-service)).

| URL | What |
|---|---|
| http://localhost:8090 | The web app; the APIs are under http://localhost:8090/api/ |
| http://localhost:8080 | Kafka UI, only with `--profile tools` added to the `up` command |

**Test accounts** (local fixtures, not real users):

| Role | Email | How it exists |
|---|---|---|
| Customer | `alice@example.com` | Register it once at http://localhost:8090/register |
| Administrator | `admin@example.com` | Seeded at startup from `ADMIN_EMAIL` and `ADMIN_PASSWORD` |

**End-to-end demo.** Register, log in, place orders for each scenario (happy path, payment
failure, stock rejection, unknown product) and read them back with curl or PowerShell:
[docs/operations.md, End-to-end demo](docs/operations.md#end-to-end-demo). The browser walkthrough
is [docs/demo.md](https://github.com/JNFernandes/ecommerce-web/blob/main/docs/demo.md) in
ecommerce-web, and the automated version runs there with `npm run e2e:stack` against
http://localhost:8090 ([docs/e2e.md](https://github.com/JNFernandes/ecommerce-web/blob/main/docs/e2e.md)).

**Stop and reset:**

```bash
docker compose --profile apps --profile tools down      # stop; volumes and data are kept
docker compose --profile apps --profile tools down -v   # reset: deletes every volume
```

Never run `down -v` casually: it deletes the Kafka log, all five PostgreSQL databases and MongoDB,
including every user, order and notification. The next `up` recreates the topics, schemas and
demo stock from scratch, and the administrator only if `ADMIN_EMAIL` and `ADMIN_PASSWORD` are set
again.

## Engineering practices

- **Spec-driven development** with [GitHub Spec Kit](https://github.com/github/spec-kit): every
  user story starts as a spec, plan and task list under `specs/` in its repository.
- **A constitution per repository** (`.specify/memory/constitution.md`) sets the non-negotiable
  rules: architecture layers, testing, security and workflow.
- **Conventional Commits** (`type(scope): summary`) and **one branch per user story**, merged
  through a pull request.
- **Quality gates** before every commit, defined in each repository: formatter, linter, type
  checks and tests with coverage thresholds. ecommerce-web, ecommerce-ai and this repository also
  run them in CI, together with gitleaks, CodeQL and dependency or image scans.
- **ADRs** in each service's `docs/adr/` record the decisions behind the design.
- **Evals as a release gate** for the AI layer: an offline tier on every pull request and a
  real-model tier gated by verdict
  ([ADR 0004](https://github.com/JNFernandes/ecommerce-ai/blob/main/docs/adr/0004-evals-as-release-gate.md),
  [evals](https://github.com/JNFernandes/ecommerce-ai/blob/main/docs/evals.md)).
- **Observability**: OpenTelemetry spans in ecommerce-ai behind an attribute allowlist, with
  per-call LLM usage and cost ([observability](https://github.com/JNFernandes/ecommerce-ai/blob/main/docs/observability.md));
  health endpoints in every HTTP service; JSON gateway access logs with `Authorization`
  redacted.
- **Security model**:
  - Identity signs RS256 JWTs; Orders, Notifications and AI verify them locally against its JWKS,
    and every service still checks roles and ownership behind the gateway.
  - The AI layer has no service account: its tools call the platform through the gateway with the
    caller's own token ([ADR 0001](https://github.com/JNFernandes/ecommerce-ai/blob/main/docs/adr/0001-token-passthrough.md)).
  - Its only mutating action, cancelling an order, runs only after the customer approves the exact
    call ([ADR 0002](https://github.com/JNFernandes/ecommerce-ai/blob/main/docs/adr/0002-human-in-the-loop-for-mutating-tools.md)).
  - The MCP server stays on the internal network; the gateway answers `404` for `/api/ai/mcp`
    ([why](docs/operations.md#routes)).

## Cross-repo CI

- **[E2E (real stack)](https://github.com/JNFernandes/ecommerce-web/blob/main/.github/workflows/e2e-stack.yml)**
  in ecommerce-web checks out this repository and every service as siblings, runs
  `docker compose --profile apps up -d --build`, waits until the stack is healthy, runs the
  Playwright specs against http://localhost:8090 and always tears down with `down -v`. It runs
  nightly, on demand (with an `infra_ref` input to test a branch of this repository) and on pull
  requests that change the end-to-end tests.
- **This repository's [CI](.github/workflows/ci.yml)** validates every compose file and profile
  combination and smoke-tests the gateway's edge rules;
  **[Security](.github/workflows/security.yml)** runs gitleaks, CodeQL and Trivy on every
  third-party image. Details: [docs/operations.md, CI and security](docs/operations.md#ci-and-security).
- **Image pinning.** Every pulled image has an exact version tag, never `latest` or a floating
  major, so a fresh pull starts the versions that wrote the volumes.
  [Dependabot](.github/dependabot.yml) proposes the bumps weekly; PostgreSQL majors are excluded
  because they need a data migration. Actions are pinned to a commit SHA.

## Roadmap: not done yet

- **Cloud deployment**: Azure Container Apps, provisioned with infrastructure as code. Today the
  platform runs only locally with Docker Compose.
- **Push-based order status**: the web app polls a pending order (every 3 s, backing off to 15 s,
  [ADR 0005](https://github.com/JNFernandes/ecommerce-web/blob/main/docs/adr/0005-polling-for-live-order-status.md)).
- **Product images**: the catalog shows placeholders; Inventory has no image field yet.
