# Brew Ledger

**Financial infrastructure for Thai independent coffee shops.** Customers
pre-order and pick up. Merchants get unit costing and profit reporting
automatically. It is a responsive web app built and run entirely on free
tiers.

[![CI](https://github.com/Waltzz62/brewledger/actions/workflows/ci.yml/badge.svg)](https://github.com/Waltzz62/brewledger/actions/workflows/ci.yml)

---

## Table of contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Testing and quality gates](#testing-and-quality-gates)
- [Deployment](#deployment)
- [Design principles (red lines)](#design-principles-red-lines)
- [How we work](#how-we-work)
- [Documentation](#documentation)
- [Project status](#project-status)

---

## What it does

Brew Ledger has two separate surfaces:

### Customer Web (`apps/shop`): public, no login

- Browse a shop's published menu at `/s/[slug]`
- Pick a pickup slot, place a pre-order, and pay by **PromptPay QR** straight
  into the merchant's own account
- Follow the order's status at `/o/[code]` or `/track`

### Owner Console (`apps/console`): phone-OTP login

- **Orders inbox** with live updates: confirm payment, then move each order
  through *accepted → making → ready → collected*. It also handles
  cancellations, refunds and bulk "ready".
- **Quick sale** for walk-in cash sales
- **Menu** management, with optional recipes (bill of materials)
- **Inventory and expenses**: manual ingredient cost entry and expense capture
- **Reports**: dashboard, P&L, profit per dish
- **Settings**: store profile, PromptPay alias, pickup capacity, shareable store link

Recipes are optional. A merchant can publish a menu and take orders without
entering one. When a recipe exists, Brew Ledger works out cost per cup and
margin. When it doesn't, the cost shows as unknown (`—`), never as zero.

---

## Architecture

```
            ┌──────────────────┐        ┌──────────────────┐
 Customer ─▶│  apps/shop       │        │  apps/console    │◀─ Merchant
            │  Next.js · Vercel│        │  Next.js · Vercel│
            └────────┬─────────┘        └────────┬─────────┘
                     │  public-* functions       │  console-* functions
                     │  + anon reads (RLS)       │  + authed reads (RLS) + Realtime
                     ▼                           ▼
            ┌─────────────────────────────────────────────────┐
            │                  Supabase                       │
            │  Edge Functions (Deno) · Postgres + RLS · Auth  │
            │  Storage · Realtime                             │
            └───────────────────────┬─────────────────────────┘
                                    │  service role (server only)
                                    ▼
                         ┌──────────────────────┐
                         │  worker/  (Render)   │  slot generation, order expiry,
                         │  Node async jobs     │  cost recalculation, daily
                         └──────────────────────┘  aggregates, web push
```

**The critical-path rule.** Render's free tier sleeps after 15 idle minutes,
and the first request after that waits 30–60 seconds for a cold start. So:

- **When a person is waiting** (menu, slots, order creation, QR, payment
  confirmation, status), the work runs in a **Supabase Edge Function**.
- **When nobody is waiting** (recomputing costs, aggregates, scheduled jobs),
  it runs on the **Render worker**.

Putting customer-blocking work on the worker counts as a defect, even when its
tests pass.

**Payments.** There is no payment gateway. Brew Ledger generates an EMVCo
PromptPay QR locally, with the merchant as payee. The money goes from the
customer's bank to the merchant's account, so the platform never holds funds.
As a result, payment confirmation is manual: the merchant taps
*ได้รับเงินแล้ว* once the transfer shows up in their banking app. See
[`docs/adr/008-direct-promptpay.md`](./docs/adr/008-direct-promptpay.md) and
[`docs/known_issues.md`](./docs/known_issues.md).

---

## Tech stack

| Layer | Technology |
|---|---|
| Front end | Next.js 16 (App Router, React 19, TypeScript), Tailwind 4, two apps on **Vercel** |
| Design system | `packages/ui`, with tokens generated from the delivered prototype in `/design` |
| Database | **Supabase Postgres** with Row Level Security; SQL migrations |
| Critical API | **Supabase Edge Functions** (Deno) |
| Async jobs | **Node worker on Render** (free tier, Singapore) |
| Auth | Supabase Auth, phone OTP |
| Payments | Direct merchant-owned **PromptPay** with a locally generated EMVCo QR |
| Notifications | Web Push (VAPID) with a polling fallback; Supabase Realtime in the console |
| Observability | Sentry (optional), webhook alerts |
| Tooling | pnpm workspaces, ESLint 9 (custom boundary rules), Vitest, Husky, GitHub Actions |

---

## Repository layout

```
apps/
  shop/             Customer Web (public, unauthenticated)
  console/          Owner Console (phone-OTP authenticated)
packages/
  ui/               Design system shared by both apps
  shared/           Types and pure helpers safe for both surfaces (money, PromptPay, serializers)
  costing/          Unit costing, BOM, margin (merchant-only, never imported by shop)
  db/               SQL migrations, seeds, generated types, DB tests
supabase/
  functions/        Edge Functions: public-* (shop) and console-* (console)
  migrations/       Migrations applied by the Supabase CLI
worker/             Render worker: async jobs only
scripts/            CI scans and ops scripts (quota check, restore drill, …)
design/             Delivered prototype and handoff spec (read only)
docs/               Specs, ADRs, DB/RLS design, ops runbooks, security notes
.github/workflows/  CI, nightly backup, keep-alive, quota monitor
```

---

## Getting started

### Prerequisites

- **Node.js 22** and **pnpm 10.18.2** (`corepack enable` picks up the pinned version)
- **Docker**, for the local Supabase stack
- The Supabase CLI is installed as a dev dependency. Run it through `pnpm exec supabase …`

### 1. Install

```bash
pnpm install
```

### 2. Start local Supabase

```bash
pnpm exec supabase start     # Postgres, Auth, Storage, Realtime (runs in the background)
pnpm db:reset                # apply migrations and seed
pnpm exec supabase status    # prints the local API URL and anon key
```

### 3. Configure environment

Copy each example file and fill in the values from `supabase status`:

| Copy | To | Key values |
|---|---|---|
| `apps/console/.env.example` | `apps/console/.env.local` | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` |
| `apps/shop/.env.example` | `apps/shop/.env.local` | same as console |
| `supabase/functions/.env.example` | `supabase/functions/.env` | `AUTH_ATTEMPTS_HASH_SALT`, `PROJECT_PUBLIC_URL` |
| `worker/.env.example` | `worker/.env` | `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL` |

> **Do not** put `SUPABASE_SERVICE_ROLE_KEY` in either app's env. It bypasses
> RLS. In development, both apps refuse to start unless their Supabase URL is
> `127.0.0.1` or `localhost`.
>
> Leave optional worker variables you aren't using (`FLOAT16_API_KEY`,
> `VAPID_PRIVATE_KEY`) **commented out**. An empty value fails config
> validation.

### 4. Run the stack

A full local stack needs these processes running at the same time:

```bash
pnpm functions:serve   # Edge Functions (separate process, required)
pnpm dev:worker        # async worker
pnpm dev               # Owner Console
pnpm dev:shop          # Customer Web
```

> **Troubleshooting:** If a shop page shows *"failed to load public store"* or a
> function returns `503 {"code":"BOOT_ERROR"}`, check that `pnpm functions:serve`
> is running. `supabase start` alone can't boot functions that import through
> the `deno.json` import map.

---

## Scripts

| Command | What it does |
|---|---|
| `pnpm dev` / `dev:shop` / `dev:worker` | Run the console, shop, or worker in dev mode |
| `pnpm build` | Build every workspace |
| `pnpm typecheck` | `tsc --noEmit` across workspaces |
| `pnpm lint` | Lint each workspace |
| `pnpm lint:boundary` | Import-boundary rules (shop can't import costing or console) |
| `pnpm lint:functions` | Lint Edge Functions |
| `pnpm lint:lifecycle` | Flag order-status writes that skip the lifecycle |
| `pnpm scan:forbidden-fields` | Check that no cost or margin field reaches public DTOs |
| `pnpm scan:forbidden-copy` | Check that no banned "nag" phrasing appears in the console or UI |
| `pnpm check:migration-numbers` | Detect duplicate or out-of-order migration numbers |
| `pnpm db:reset` / `db:push` / `db:diff` | Reset local DB / push to the linked project / diff the schema |
| `pnpm db:types` | Regenerate `packages/db/src/types.ts` from the schema |
| `pnpm ops:check-quota` / `ops:restore-drill` | Free-tier quota check / backup restore drill |

---

## Testing and quality gates

```bash
pnpm -r --if-present test      # Vitest across all workspaces
```

Every push and PR runs these CI checks ([`.github/workflows/ci.yml`](./.github/workflows/ci.yml)):

1. Secret scan (gitleaks, full history), typecheck, lint, import boundary, order lifecycle scan
2. Build, plus a route bundle-size budget
3. Forbidden-field scans on source **and** the built shop bundle
4. Migration-number check
5. All workspace tests: unit, DB/RLS, Edge Function snapshots, auth-guard probe

Before adding a migration, run `pnpm check:migration-numbers` locally as well
as relying on CI.

---

## Deployment

| Component | Target | Notes |
|---|---|---|
| `apps/shop` | Vercel project 1 | Public Customer Web; functions pinned to `sin1` (Singapore, same region as Supabase) |
| `apps/console` | Vercel project 2 | Owner Console; also `sin1` |
| Database, Auth, Functions | Supabase (`brewledger-dev`, `brewledger-prod`) | `pnpm db:push`; function secrets via `supabase secrets set` |
| `worker/` | Render (free, Singapore) | Defined in [`render.yaml`](./render.yaml); health check at `/healthz` |

Scheduled GitHub Actions keep the free tiers running:

- **`backup.yml`**: nightly `pg_dump` with 90-day retention (Supabase Free has no backups)
- **`keepalive.yml`**: pings every 6 hours so Supabase doesn't pause, plus a morning Render warm-up
- **`quota.yml`**: daily database and storage quota check with alerts

See [`docs/ops/free_tier.md`](./docs/ops/free_tier.md) for every limit and how
it's handled.

---

## Design principles (red lines)

These take priority over convenience and deadlines.

- **RL-1: Money never touches the platform.** No balance, wallet, escrow or
  payout tables, and no bank account details stored. Every QR names the
  merchant as payee, and a test checks this on every build.
- **RL-2: Recipes are optional, and unknown cost is `null`, never `0`.** A zero
  cost would show a fake 100% margin. The UI never pressures merchants to
  fill in recipes.
- **RL-3: Customer Web never exposes cost, margin, profit, expense, stock or
  store totals.** This is enforced first by Row Level Security (only four
  `anon` SELECT policies exist), then by import-boundary lint rules and
  allow-list serializers that build public DTOs field by field.

Rules that apply throughout the code:

- **Money is integer satang** (1 THB = 100 satang). Money columns end in
  `_satang`, and money is never stored as a float.
- **Cost is snapshotted at sale**, so past profit doesn't change when
  ingredient prices do.
- **Thai-first UI**: line height ≥ 1.5, tap targets of 56 px for order-status
  buttons and 44 px elsewhere, tested at 375 px with long Thai names.

Full detail: [`CLAUDE.md`](./CLAUDE.md) and
[`docs/data_dictionary.md`](./docs/data_dictionary.md).

---

## How we work

- **The spec drives the work.** [`BrewLedger_WBS_Dictionary.md`](./BrewLedger_WBS_Dictionary.md)
  defines scope and acceptance criteria for every work package. Read the
  relevant entry before making a non-trivial change.
- **Design is already settled.** The UI was delivered as an interactive
  prototype (`/design`, never edited) with a handoff spec in `docs/design/`.
  Front-end work implements that spec. When sources conflict, use this order:
  red lines → `state_matrix.md` (exact Thai copy) → `interaction_spec.md` →
  `component_inventory.md` → prototype.
- **Writers and reviewers are separate.** Work moves through roles that don't
  overlap: architect → engineer → QA → red-line reviewer (see
  [`.claude/agents/WORKFLOW.md`](./.claude/agents/WORKFLOW.md)). The person
  who implements an entry can't mark it done.
- **Progress is tracked** in [`PROGRESS.md`](./PROGRESS.md), with commit refs
  and review notes for each WBS entry.
- **The pre-commit hook** (Husky) runs a gitleaks secret scan on staged files
  if gitleaks is installed, plus the migration-number check. CI also scans
  the full history for secrets.

---

## Documentation

| Topic | Where |
|---|---|
| Scope and acceptance criteria | [`BrewLedger_WBS_Dictionary.md`](./BrewLedger_WBS_Dictionary.md) |
| Status per WBS entry | [`PROGRESS.md`](./PROGRESS.md) |
| Developer orientation | [`CLAUDE.md`](./CLAUDE.md) |
| Architecture decisions | [`docs/adr/`](./docs/adr/) |
| Schema, RLS, query plans | [`docs/db/`](./docs/db/) |
| API surfaces (public vs. console) | [`docs/api/`](./docs/api/) |
| UI spec (states, copy, components) | [`docs/design/`](./docs/design/) |
| Ops: auth, Render, free tier, observability | [`docs/ops/`](./docs/ops/) |
| Keys, secrets, RLS policy | [`docs/security/`](./docs/security/) |
| Known limitations | [`docs/known_issues.md`](./docs/known_issues.md) |

---

## Project status

Pilot stage. Phases 2–7 of the WBS (design port, platform, auth and
onboarding, order loop, manual costing, reports) are mostly done. Phase 8
(QA, security hardening, deployment) hasn't started yet. **Bill OCR (WBS
6.2/6.3) is deferred**, so ingredient costs are entered by hand for now. See
[`PROGRESS.md`](./PROGRESS.md) for the current state of each entry.
