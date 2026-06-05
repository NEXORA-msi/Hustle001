# HustleWise

HustleWise is a full-stack fintech web app for tracking expenses/income, managing budgets, hitting savings goals, discovering side hustles, and getting AI-powered financial coaching — created by Muhammad Sharif Ismail.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/hustlewise run dev` — run the frontend (port 25252)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/scripts run seed-hustles` — seed 20 hustle listings into DB
- Required env: `DATABASE_URL` — Postgres connection string
- Required env: `OPENAI_API_KEY` — OpenAI key for AI Coach feature
- Required env: `SESSION_SECRET` — session signing secret

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Tailwind CSS v4, Recharts, Wouter routing
- Auth: Clerk (Replit-managed, dev instance)
- API: Express 5 (port 8080, path prefix `/api`)
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- AI: OpenAI GPT-4o-mini with SSE streaming
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — source-of-truth API contract (OpenAPI 3.0)
- `lib/db/src/schema/` — all Drizzle table definitions
- `lib/db/src/schema/index.ts` — barrel export of all schemas
- `lib/api-zod/src/generated/` — generated Zod validators (from codegen)
- `artifacts/api-server/src/routes/` — all Express route handlers
- `artifacts/api-server/src/app.ts` — Express app setup (CORS, Clerk middleware)
- `artifacts/hustlewise/src/pages/` — all React page components
- `artifacts/hustlewise/src/lib/api.ts` — apiFetch() helper for API calls
- `artifacts/hustlewise/src/lib/queryClient.ts` — React Query client
- `artifacts/hustlewise/src/index.css` — dark theme CSS variables
- `scripts/src/seed-hustles.ts` — hustle marketplace seed data

## Architecture decisions

- **No JWT auth middleware on routes**: All routes receive `userId` as a query string parameter (or request body) from the authenticated frontend (Clerk provides userId client-side). This simplifies the API layer — no server-side token verification per request.
- **Replit AI integrations NOT used**: User provided their own `OPENAI_API_KEY` directly; the `openai` npm package is installed directly in `api-server`, bypassing the `integrations-openai-ai-server` lib.
- **SSE streaming for AI responses**: The AI Coach streams responses using Server-Sent Events, writing chunks as `data: {...}\n\n` lines and storing the full response in DB after streaming completes.
- **Currency in RM (Malaysian Ringgit)**: All monetary values displayed as RM prefix.
- **Numeric amounts stored as `numeric` (string) in Postgres, parsed to float in route handlers** before returning JSON.

## Product

- **Dashboard**: Financial health score, monthly income/expense KPIs, 6-month trend chart, spending breakdown pie chart, recent transactions
- **Expenses**: Add/delete expenses by category with search and filter
- **Income**: Track multiple income streams (Salary, Freelance, Side Hustle, etc.)
- **Budget Planner**: Set monthly income, payday date, savings % → auto-calculate daily/weekly limits
- **Savings Goals**: Create goals, track progress, contribute funds, celebrate completion
- **Financial Calendar**: Add and view paydays, bill dates, and reminders on a monthly calendar
- **Hustle Hub**: Browse 20 curated Malaysian-context side hustles, filter by category/skill, bookmark favorites
- **AI Coach**: GPT-4o-mini streaming chat with financial coaching persona (HustleWise AI), multi-conversation history
- **Notifications**: In-app notification center with read/unread state
- **Profile**: Edit name/occupation, view achievements/badges

## User preferences

- Creator: Muhammad Sharif Ismail — always credit in footer and in AI system prompt responses
- Dark fintech theme: bg #050B18, cards #0F172A, accent #22C55E green, glassmorphism cards
- Currency: RM (Malaysian Ringgit)

## Gotchas

- After schema changes in `lib/db/src/schema/`, always run `pnpm --filter @workspace/db run push`
- After OpenAPI spec changes (`lib/api-spec/openapi.yaml`), run `pnpm --filter @workspace/api-spec run codegen`
- `pnpm run typecheck:libs` must run before leaf package typechecks if lib schemas changed
- The `integrations-openai-ai-server` lib uses `AI_INTEGRATIONS_OPENAI_*` env vars — do NOT use it; use `openai` directly in `api-server`
- `@clerk/themes` must be in `devDependencies` of `artifacts/hustlewise` (not in root)
- The queryClient must live at `artifacts/hustlewise/src/lib/queryClient.ts`

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- See the `clerk-auth` skill for Clerk configuration details
