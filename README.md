<p align="center">
  <img width="3061" height="1312" alt="Harshil Dholakiya — Backend Developer" src="https://github.com/user-attachments/assets/4fd1e092-3725-4d59-823d-c47b676cd1b3" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/harshildholakiya"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:harshil0518@gmail.com"><img src="https://img.shields.io/badge/Email-harshil0518%40gmail.com-1E293B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Location-Gujarat%2C%20India-059669?style=for-the-badge" alt="Location" />
</p>

### About Me

Backend Engineer with **2+ years of production experience** architecting multi-tenant SaaS & ERP systems in **Node.js, NestJS, TypeScript, PostgreSQL, MongoDB, and Redis**.

- Built and maintained **8 NestJS microservices** powering a multi-tenant ERP platform, authoring **120+ zero-downtime TypeORM migrations** and optimizing critical API latencies by up to **99% (74s → 500ms)**.
- Led a **zero-downtime migration of 85+ tables/modules** from MongoDB (Mongoose) to PostgreSQL (TypeORM) while preserving full API parity and data integrity.
- Focused on **distributed backend reliability**: ACID double-entry ledgers, deadlock-free row locking, atomic Redis Lua rate limiting, transactional outbox patterns, BullMQ async pipelines, Docker, and automated CI/CD.

---

### Live Production Backend Projects (All Dockerized, CI-Tested & Interactive)

> Every project below is deployed live with an interactive **Swagger UI (`/docs`)**, automated **GitHub Actions CI**, and a **multi-stage Alpine Dockerfile**. *(Hosted on Render's free tier — first request after idle may take ~30–50s to cold-start.)*

| Project | Stack | Key Engineering Problems Solved | Links |
| :--- | :--- | :--- | :--- |
| **VaultLedger** *(Flagship)* | NestJS · PostgreSQL · Prisma · Redis · Prometheus · k6 | ACID double-entry ledger in integer minor units, deadlock-free `SELECT ... FOR UPDATE ORDER BY id ASC`, two-layer Redis+PG idempotency, `SKIP LOCKED` outbox webhooks, `/metrics` & zero-drift trial balance | [Repo](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FHarshil185%2Fvaultledger-be) · [Live Swagger](https://www.google.com/search?q=https%3A%2F%2Fvaultledger-be.onrender.com%2Fdocs) |
| **RateShield** | Node.js · Fastify · Upstash Redis (Lua) · PostgreSQL · Prisma · k6 | Atomic Redis `ZSET` Lua sliding-window rate limiter, SHA-256 read-through auth cache with instant revocation, non-blocking async batch usage metering (`createMany`), RFC `X-RateLimit-*` headers | [Repo](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FHarshil185%2Frateshield-be) · [Live Swagger](https://www.google.com/search?q=https%3A%2F%2Frateshield-be.onrender.com%2Fdocs) |
| **DocuPulse** | NestJS · MongoDB Atlas · BullMQ · Redis · RxJS SSE | Prioritized BullMQ ingestion workers for `.pdf`/`.md`/`.txt`, overlapping text chunker, real-time `@Sse()` progress streaming, and strict tenant-isolated MongoDB `$text` search | [Repo](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FHarshil185%2Fdocupulse-be) · [Live Swagger](https://www.google.com/search?q=https%3A%2F%2Fdocupulse-be.onrender.com%2Fdocs) |
| **FlagForge** | NestJS · PostgreSQL · Prisma · Supertest | Multi-environment (`DEV`/`STAGING`/`PROD`) feature flags, deterministic SHA-256 canary bucketing (`0–99`), attribute targeting rules, N+1-free batch evaluation & transactional audit diffs | [Repo](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FHarshil185%2Fflagforge-be) · [Live Swagger](https://www.google.com/search?q=https%3A%2F%2Fflagforge-be.onrender.com%2Fdocs) |
| **HookRelay** | Node.js · Fastify · MongoDB Atlas · Docker | Raw-body HMAC-SHA256 webhook signature verification (`timingSafeEqual`), 5-minute replay-attack guard, idempotency deduplication, exponential backoff worker & Dead-Letter Queue replay | [Repo](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FHarshil185%2Fhookrelay-be) · [Live Swagger](https://www.google.com/search?q=https%3A%2F%2Fhookrelay-be.onrender.com%2Fdocs) |

---

### Core Technical Stack

- **Languages & Frameworks:** TypeScript, JavaScript (ES2022), Node.js, NestJS, Fastify, Express.js, GraphQL
- **Databases & ORMs:** PostgreSQL (Neon), MongoDB (Atlas), Redis (Upstash / Lua), Prisma, TypeORM, Mongoose
- **Distributed Systems & Security:** Microservices, Multi-Tenancy, ACID Transactions & Row Locking, Transactional Outbox, BullMQ, SSE / Socket.io, RBAC, JWT, OAuth, HMAC-SHA256
- **DevOps, Testing & Observability:** Docker (Multi-Stage Builds), GitHub Actions CI/CD, Prometheus (`prom-client`), Jest, Supertest, `node:test`, k6 Load Testing, OpenAPI / Swagger, Pino, AWS S3

---

### Let's Connect

Open to **Backend Developer (Node.js / NestJS / TypeScript / JavaScript)** roles — feel free to reach out on [LinkedIn](https://www.google.com/search?q=https%3A%2F%2Flinkedin.com%2Fin%2Fharshildholakiya) or at **harshil0518@gmail.com**.
