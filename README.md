# Order Execution Engine

A production-ready backend that watches on-chain liquidity, waits for a target price, and fires the swap the moment the market moves in your favor. It combines a resilient job queue, Prisma-backed state, and WebSocket push updates so frontends can show every stage of an order’s life cycle.

---

## Table of Contents

1. [Highlights](#highlights)
2. [System Overview](#system-overview)
3. [Getting Started](#getting-started)
4. [Runtime Commands](#runtime-commands)
5. [Configuration Reference](#configuration-reference)
6. [APIs & Realtime Feeds](#apis--realtime-feeds)
7. [Execution Flow](#execution-flow)
8. [Architecture](#architecture)
9. [Deployment Notes](#deployment-notes)
10. [Testing Strategy](#testing-strategy)
11. [Troubleshooting](#troubleshooting)
12. [License](#license)

---

## Highlights

- ✅ *True limit orders* – waits up to five minutes for market price to cross the target before executing.
- 🔀 *DEX routing* – compares Raydium and Meteora quotes on every poll, so each order gets the best venue available.
- 📡 *Live status streaming* – WebSocket pushes every state change (pending → routing → ... → confirmed).
- 🧱 *Fault tolerant queue* – BullMQ + Upstash Redis, 10 concurrent workers, 100 jobs/minute, three retries with exponential backoff.
- 🧪 *Deterministic mocks* – Dex router and executor simulate latency/price drift, making it easy to extend toward mainnet integrations.

---

## System Overview

| Concern              | Implementation detail                                                                    |
|---------------------|-------------------------------------------------------------------------------------------|
| API surface         | Express + TypeScript (src/api)                                                          |
| Persistence         | PostgreSQL via Prisma (src/db, prisma/schema.prisma)                                  |
| Job orchestration   | BullMQ queue + worker (src/queue) backed by Upstash Redis                               |
| Routing logic       | Mock DEX router selecting the best price between Raydium & Meteora (src/dex)            |
| Execution engine    | Mock executor returning tx hashes & prices (src/execution)                              |
| Realtime transport  | ws package broadcasting per-order streams (src/ws)                                    |
| Logging             | Structured logger wrapper (src/utils/logger.ts)                                         |

---

## Getting Started

### 1. Prerequisites

- Node.js *18+* (LTS strongly preferred)
- PostgreSQL database
- Redis instance compatible with BullMQ (Upstash REST URL works via TLS)

### 2. Install dependencies

bash
npm install


### 3. Configure environment

Create .env:


DATABASE_URL="postgres://user:pass@host:5432/db"
UPSTASH_REDIS_REST_URL="https://example.upstash.io"
UPSTASH_REDIS_REST_TOKEN="upstash-token"
PORT=3000
NODE_ENV=development


### 4. Prepare Prisma

bash
npm run prisma:generate
npm run prisma:migrate


---

## Runtime Commands

| Scenario      | Command                      |
|---------------|------------------------------|
| Development   | npm run dev                |
| Build TS      | npm run build              |
| Production    | npm start (after build)    |
| Test suite    | npm test                   |

The default HTTP server listens on PORT (3000 by default) and shares the same port for the WebSocket endpoint.

---

## Configuration Reference

| Variable                     | Description                                                                              |
|-----------------------------|------------------------------------------------------------------------------------------|
| DATABASE_URL              | PostgreSQL connection string used by Prisma                                              |
| UPSTASH_REDIS_REST_URL    | Upstash REST URL – the hostname is converted to a TLS Redis connection on port 6379     |
| UPSTASH_REDIS_REST_TOKEN  | Token/password for the Redis instance                                                    |
| PORT                      | Express + WebSocket port                                                                 |
| NODE_ENV                  | development, production, etc.                                                        |

Queue tuning (hard-coded defaults):

| Setting              | Value                                |
|----------------------|--------------------------------------|
| Worker concurrency   | 10                                   |
| Rate limit           | 100 jobs / 60 seconds                |
| Job attempts         | 3                                    |
| Backoff              | Exponential (2s → 4s → 8s)           |
| Price poll interval  | 5 seconds                            |
| Max wait window      | 5 minutes                            |

---

## APIs & Realtime Feeds

### REST

#### POST /api/orders/execute

Creates a limit order.

json
{
  "orderType": "limit",
  "tokenIn": "SOL",
  "tokenOut": "USDC",
  "amount": 1,
  "targetPrice": 185
}


Response:

json
{ "orderId": "uuid-1234" }


#### GET /api/orders/:orderId

Returns the current DB record (status, tx hash, price, selected DEX, etc.).

### WebSocket

Connect with ws://localhost:3000?orderId=<orderId>.

Typical lifecycle:


pending → routing → waiting-price → building → submitted → confirmed


Failure conditions result in failed along with failureReason.

Example payload:

json
{
  "orderId": "uuid-1234",
  "status": "waiting-price",
  "timestamp": "2025-11-19T18:30:00.000Z",
  "data": {
    "selectedDex": "Raydium",
    "bestPrice": 183.5
  }
}


---

## Execution Flow

1. *Create order* – API validates payload, persists to PostgreSQL, enqueues BullMQ job.
2. *Routing* – worker fetches quotes from Raydium & Meteora mock endpoints, selects best price.
3. *Price watch* – polls every 5 seconds until price >= targetPrice or timeout (5 minutes).
4. *Build & execute* – transaction is built and the mock executor returns txHash + executedPrice.
5. *Confirm* – DB updated, WebSocket clients notified, queue job completes.

Timeouts or thrown errors mark the order as failed; BullMQ retries up to three times before giving up.

---

## Architecture


src/
  api/          # HTTP handlers
  queue/        # BullMQ queue + worker logic
  dex/          # Quote aggregation (Raydium/Meteora)
  execution/    # Mock executor
  ws/           # WebSocket manager
  db/           # Prisma client
  utils/        # Logger + helpers
  types/        # Shared TypeScript types


Key design choices:

- All services share a single Redis connection descriptor derived from the Upstash REST URL.
- Worker logic is surface-area small—status updates and DB writes are centralized to keep invariants tight.
- WebSocket manager keeps per-order connection sets, so one order can be observed from multiple clients safely.

---

## Deployment Notes

### Render

1. New Web Service → connect repo.
2. Build command: npm install && npm run prisma:generate && npm run build
3. Start command: npm start
4. Configure required environment variables.

### Fly.io

1. fly launch
2. fly secrets set DATABASE_URL=...
3. fly deploy

Both platforms need the same set of secrets: DATABASE_URL, UPSTASH_REDIS_REST_URL, UPSTASH_REDIS_REST_TOKEN, PORT, NODE_ENV.

---

## Testing Strategy

- *Unit & integration tests* via Jest (npm test)
- Included Postman collection (postman_collection.json) to exercise the REST API and WebSocket handshake.
- Focus areas:
  - Quote selection accuracy
  - Price-watch timeout logic
  - Order validation & persistence
  - Worker retries + backoff
  - WebSocket lifecycle and reconnect behavior

---

## Troubleshooting

| Symptom                               | Likely cause & fix                                                          |
|--------------------------------------|-----------------------------------------------------------------------------|
| Redis credentials not found        | Missing UPSTASH_REDIS_* env vars                                         |
| Orders stuck in pending            | Worker not running or Redis connection failure – check worker logs         |
| WebSocket closes immediately         | orderId query param missing                                              |
| Prisma migration errors              | Ensure DB is reachable; rerun npm run prisma:migrate                     |
| EBADENGINE warnings on install     | Your Node version doesn’t match Jest engines; use LTS (18/20/22) to silence|

---

## License

MIT © Order Execution Engine Contributors