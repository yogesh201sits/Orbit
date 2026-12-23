<p align="center">
  <img src="./assets/orbit-logo.png" alt="Orbit Logo" width="420" />
</p>

<p align="center">
  <strong>Durable workflow execution engine, distributed scheduler, and worker runtime built on Bun, TypeScript, and PostgreSQL.</strong>
</p>

<p align="center">
  <a href="https://bun.sh"><img src="https://img.shields.io/badge/Bun-1.3.14-000000?style=for-the-badge&logo=bun&logoColor=white" alt="Bun" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" /></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" /></a>
  <a href="https://www.prisma.io/"><img src="https://img.shields.io/badge/Prisma-7-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" /></a>
  <a href="https://hono.dev/"><img src="https://img.shields.io/badge/Hono-4-E36002?style=for-the-badge&logo=hono&logoColor=white" alt="Hono" /></a>
  <a href="https://nextjs.org/"><img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" /></a>
  <a href="https://zod.dev/"><img src="https://img.shields.io/badge/Zod-3-3E67B1?style=for-the-badge&logo=zod&logoColor=white" alt="Zod" /></a>
  <a href="https://github.com/yogesh201sits/Orbit"><img src="https://img.shields.io/github/last-commit/yogesh201sits/Orbit?style=for-the-badge&logo=github&color=6E40C9" alt="Last Commit" /></a>
</p>

---

## Overview

**Orbit** is a modular, durable execution platform built with **Bun**, **TypeScript**, and **PostgreSQL**. It separates the **Control Plane** (API metadata, versioning, scheduling, run dispatch, and observability) from the **Execution Plane** (developer-hosted worker processes running real TypeScript workflow handlers), ensuring workflows survive crashes, restarts, and distributed failures without losing state or repeating completed steps.

## Key Features

- **Durable Step Execution (`@durable/engine`)** — Persists intermediate step outputs in PostgreSQL so interrupted workflows resume from their exact last completed step, with configurable retries, exponential backoff + jitter, per-step timeouts, and cooperative `AbortSignal` cancellation.
- **Distributed Worker Runtime (`@durable/worker`)** — Atomic job claiming via PostgreSQL `SELECT ... FOR UPDATE SKIP LOCKED`, monotonic lease fencing to prevent split-brain execution, proactive heartbeats, and automatic crash recovery.
- **Distributed Scheduler (`@durable/scheduler`)** — One-time delayed runs (`runAt` / `delayMs`) and recurring cron schedules with timezone support (`croner`), multi-instance coordination, and transactional run dispatch.
- **Control Plane HTTP API (`@durable/api`)** — Built on Hono with Zod schema validation, SHA-256 hashed API key authentication, tenant isolation, idempotent run dispatch, and health/readiness probes.
- **Function-First SDK (`@durable/sdk`)** — Type-safe client and workflow authoring primitives for registering versions, triggering runs, and running workers.
- **PostgreSQL Storage Layer (`@durable/storage`)** — Prisma 7 with `@prisma/adapter-pg`, transaction-aware repositories, optimistic concurrency control, and soft deletion for tenants and workflows.
- **Web Dashboard (`apps/dashboard`)** — Next.js 16 + React 19 + Tailwind CSS + Clerk authentication UI for managing and observing workflows.

---

## Monorepo Architecture

```text
orbit/
├── apps/
│   └── dashboard/          # Next.js web dashboard (Clerk, Tailwind CSS, Framer Motion)
├── packages/
│   ├── api/                # @durable/api — Hono HTTP Control Plane
│   ├── engine/             # @durable/engine — Durable workflow execution & recovery
│   ├── scheduler/          # @durable/scheduler — One-time & cron workflow scheduling
│   ├── sdk/                # @durable/sdk — Developer-facing TypeScript SDK
│   ├── shared/             # @durable/shared — Shared types and status definitions
│   ├── storage/            # @durable/storage — Prisma 7 schema, migrations & repositories
│   └── worker/             # @durable/worker — Distributed worker lifecycle & lease fencing
└── tests/
    └── integration/        # Cross-package integration tests
```

### Package Documentation

| Package / App | Description | Docs |
| :--- | :--- | :--- |
| `@durable/api` | Control Plane HTTP API (Hono, Zod, API key auth) | [packages/api/README.md](./packages/api/README.md) |
| `@durable/engine` | Durable step execution, retries, timeouts & recovery | [packages/engine/README.md](./packages/engine/README.md) |
| `@durable/scheduler` | One-time & recurring cron scheduler | [packages/scheduler/README.md](./packages/scheduler/README.md) |
| `@durable/sdk` | TypeScript SDK for authoring & running workflows | [packages/sdk/README.md](./packages/sdk/README.md) |
| `@durable/worker` | Distributed worker runtime, heartbeats & lease fencing | [packages/worker/README.md](./packages/worker/README.md) |
| `@durable/storage` | Prisma 7 schema, migrations & PostgreSQL repositories | — |
| `@durable/shared` | Shared status enums and common utilities | — |
| `dashboard` | Next.js web UI | [apps/dashboard/README.md](./apps/dashboard/README.md) |

---

## Getting Started

### Prerequisites

- [Bun](https://bun.sh) `v1.3.14` or later
- [PostgreSQL](https://www.postgresql.org/)

### 1. Install Dependencies

```bash
bun install
```

### 2. Configure Environment & Database

Copy `packages/storage/.env.example` to `packages/storage/.env` and set `DATABASE_URL` to your PostgreSQL connection string:

```bash
cp packages/storage/.env.example packages/storage/.env
```

Generate the Prisma client and run migrations from the repository root:

```bash
bun run db:generate
bun run db:migrate:dev
```

> **Note:** Workflow event sequence allocation, run revisions, job leases, workflow activation, and outbox writes are performed in transaction-aware repository paths. Tenant and workflow deletion use soft deletion; permanent cleanup belongs to a separate retention process.

### 3. Verify Setup

```bash
bun run typecheck
```

---

## SDK Quickstart (`@durable/sdk`)

`@durable/sdk` is the developer-facing TypeScript SDK for authoring durable workflows, registering metadata with the Control Plane, and executing workflows on workers.

### 1. Initialize the Client

```ts
import { Orbit } from "@durable/sdk";

export const orbit = new Orbit({
  apiKey: process.env.ORBIT_API_KEY!,
  baseUrl: process.env.ORBIT_API_URL ?? "http://localhost:3000",
  timeoutMs: 30_000,
});
```

### 2. Define a Durable Workflow

```ts
import { z } from "zod";
import { orbit } from "./orbit";

export const processOrder = orbit.workflow(
  {
    id: "process-order",
    version: 1,
    name: "Process Customer Order",
    inputSchema: z.object({
      orderId: z.string(),
      amount: z.number().positive(),
    }),
  },
  async ({ input, step, context }) => {
    const payment = await step.run(
      "charge-payment",
      async () =>
        chargeCard({
          orderId: input.orderId,
          amount: input.amount,
          idempotencyKey: context.idempotencyKey,
        }),
      { retries: 3, timeout: "30s" }
    );

    step.compensate("refund-payment", async () => {
      await refundCard(payment.chargeId);
    });

    await step.sleep("wait-before-receipt", "5m");

    await step.emit("order.processed", { orderId: input.orderId });

    return { chargeId: payment.chargeId };
  }
);
```

**Available Step Primitives:**
- `step.run(id, fn, options)` — Execute and persist a durable step with retries, timeouts, and automatic idempotency keys.
- `step.sleep(id, duration)` — Durably suspend execution (`"500ms"`, `"10s"`, `"15m"`, `"2h"`, `"1d"`) without holding worker slots.
- `step.waitForEvent(id, options)` — Pause until a matching external event arrives (with optional timeout and `correlationKey`).
- `step.emit(event, payload, options)` — Emit an event to Orbit event storage and the transactional outbox.
- `step.parallel(tasks)` — Run multiple durable steps concurrently with a typed tuple result.
- `step.compensate(id, fn)` — Register LIFO saga compensation handlers that run automatically if a later step fails.
- `step.child(id, workflow, input, options)` — Invoke another registered workflow as a durable child run.

### 3. Register, Run Workers & Trigger Runs

```ts
// Register workflow metadata with the Control Plane
await orbit.register([processOrder]);

// Register handlers on a Worker (Execution Plane)
orbit.registerInWorker(worker, [processOrder]);
await worker.start();

// Trigger a run with idempotency
const { run } = await orbit.runs.create("process-order", {
  input: { orderId: "ord_100", amount: 250 },
  idempotencyKey: "req_ord_100",
});

// Inspect, cancel, retry, or schedule
const details = await orbit.runs.get(run.id);
await orbit.schedules.create({
  workflowId: "process-order",
  cronExpression: "0 9 * * 1-5",
  timezone: "America/New_York",
  input: { orderId: "ord_daily", amount: 100 },
});
```

For full SDK documentation, error classes, and examples, see [packages/sdk/README.md](./packages/sdk/README.md) and [packages/sdk/examples](./packages/sdk/examples).

---

## Scripts

Run any of the following from the repository root:

| Command | Description |
| :--- | :--- |
| `bun run typecheck` | Run TypeScript typechecking across the workspace |
| `bun run test` | Run unit & package tests (`bun test packages`) |
| `bun run test:integration` | Run integration tests (`bun test tests/integration`) |
| `bun run test:all` | Run all tests across packages and integration suites |
| `bun run test:watch` | Run tests in watch mode |
| `bun run dashboard:dev` | Start the Next.js dashboard in development mode |
| `bun run dashboard:build` | Build the Next.js dashboard for production |
| `bun run dashboard:start` | Start the built Next.js dashboard |
| `bun run db:generate` | Generate the Prisma client |
| `bun run db:migrate:dev` | Create and apply development migrations |
| `bun run db:migrate:deploy` | Apply pending migrations in production |
| `bun run db:migrate:status` | Check Prisma migration status |
| `bun run db:studio` | Open Prisma Studio |
| `bun run clean` | Remove root `node_modules` |
