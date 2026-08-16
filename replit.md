# Harborline Warehouse Ops

A local-first warehouse operations control center for inventory, fulfillment decisions, workflow execution, exceptions, analytics, notifications, and explainable operational assistance.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm --filter @workspace/warehouse-ops run dev` — run the warehouse control center
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/warehouse-ops/src/App.tsx` — warehouse UI, deterministic decision engine, local persistence, seeded operational scenario, and route views
- `artifacts/warehouse-ops/src/index.css` — Harborline control-center theme and responsive layout utilities
- `artifacts/warehouse-ops` — deployable web artifact
- `attached_assets/` — original product brief

## Architecture decisions

- The first build is local-first because the requested external Supabase connection was not accepted; operational data is persisted in browser localStorage.
- Core inventory, allocation, priority, risk, loss, reorder, and workflow calculations are deterministic and do not depend on AI.
- The seeded Wireless Keyboard scenario is intentionally actionable: stock changes affect allocation, shortage, risk, alerts, and recommendations.
- External email, WhatsApp, SMS, desktop delivery, and cloud sync are represented as explicit unavailable/not-connected states rather than fake delivery statuses.

## Product

Harborline gives warehouse managers a live view of what needs attention, why an order is at risk, what inventory is affected, what action is recommended, what could be lost by waiting, and how the operation changes after the issue is resolved. It covers inventory, orders, allocation, picking, packing, QC, dispatch, exceptions, notifications, analytics, an operations assistant, and settings.

## User preferences

- Keep important operational decisions explainable: show the reason and consequence, not only a status badge.
- Never present unavailable external integrations as if they sent a real message.

## Gotchas

- Use Settings → Reset sample data to restore the seeded scenario; this resets browser-local warehouse data.
- Notification channel toggles currently save local preferences only; they do not send external messages until integrations are connected.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
