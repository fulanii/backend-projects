# Backend Projects

A collection of backend projects and practice exercises I've built to go deeper on backend engineering: APIs, databases, concurrency, distributed systems, and reliability. Bigger projects live in their own repos; smaller exercises live in folders here.

## Why I build these by hand

I use AI tools in my day-to-day work, but not to write the code here. These projects are for learning, so I write the code, track down the bugs and dig through the docs myself. I want to understand how these systems work and why they break, not just have a working repo.

## Projects

| Project | What it is | Stack | Status |
|---------|------------|-------|--------|
| [Durable Payments Pipeline](https://github.com/fulanii/temporal-project) | Payment workflows that retry failed steps, refund automatically when an order can't be completed, and resume after crashes | Python, Temporal, FastAPI | ✅ Done |
| [Race-Condition Wallet](https://github.com/fulanii/Race-Condition-Wallet) | Concurrent money transfers made safe with transactions and row locks | Python, DRF, PostgreSQL | ✅ Done |
| Job Queue in Go | Worker pool with retries, backoff and graceful shutdown | Go | 🔜 Planned |
| Durable AI Agent | AI agent that calls tools, survives crashes and waits for human approval | Python, Temporal | 🔜 Planned |
| Kafka Mini Ledger | Event-driven ledger that updates balances exactly once | Python, Kafka | 🔜 Planned |
| Webhook Chaos Tester | Tool that sends duplicate, out-of-order and forged webhooks to test how apps handle them | Python | 🔜 Planned |

## Exercises

Short practice projects on core backend concepts. Each one is in its own folder.

| Folder | Concept | Status |
|--------|---------|--------|
| `rest-api/` | REST API design: validation, status codes, pagination | 🔜 |
| `auth/` | Password hashing, JWT access and refresh tokens | 🔜 |
| `authorization/` | Users can only access their own data | 🔜 |
| `rate-limiter/` | Rate limiting with Redis | 🔜 |
| `caching/` | Caching with Redis, TTLs and invalidation | 🔜 |
| `background-jobs/` | Background jobs with retries | 🔜 |
| `query-performance/` | Indexes, slow queries, N+1 fixes | 🔜 |
| `webhooks/` | Signature verification and idempotency | 🔜 |

## About

I'm [Yassine](https://yassinecodes.dev), a backend engineer working mostly with Python, FastAPI, Django and PostgreSQL.
