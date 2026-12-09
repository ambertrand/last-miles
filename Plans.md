# Running Shoe Analytics — Engineering Implementation Plan

**Companion:** [Product.md](Product.md) · **Status:** Proposed

## 1. Delivery strategy
Build a modular monolith using Next.js App Router, TypeScript, Supabase Auth and PostgreSQL. Deploy a usable manual-entry MVP before adding external integrations. The original 2–4 week estimate applies to a tightly scoped prototype; allow roughly 4–6 weeks of focused solo work for the full MVP below, with additional time for integrations. Estimates are planning assumptions, not commitments.

## 2. Technology decisions
| Layer | Proposed technology | Rationale |
|---|---|---|
| Web | Next.js, React, TypeScript | Full-stack framework, server rendering and route handlers |
| UI | Tailwind CSS, shadcn/ui, Recharts | Accessible primitives and analytics visualization |
| Database/Auth | Supabase PostgreSQL, Supabase Auth, @supabase/ssr | Managed relational database and session support |
| Validation | Zod | Shared input contracts |
| Testing | Vitest, Testing Library, Playwright, pgTAP or SQL policy tests | Unit, component, end-to-end and database security coverage |
| Tooling | pnpm, ESLint, Prettier, Supabase CLI, Docker | Reproducible local development |
| CI/CD | GitHub Actions, Vercel, Supabase | Automated checks and straightforward deployment |
| Observability | Structured logs; Sentry optional | Diagnose failures without exposing user data |

Use supported stable releases at setup and commit the lockfile. Avoid Redis, Kubernetes, separate microservices and payment infrastructure until justified.

## 3. Target architecture
```mermaid
flowchart TD
  U[Runner browser] --> N[Next.js App Router]
  N --> A[Supabase Auth]
  N --> S[Server actions / route handlers]
  S --> D[Domain services and validation]
  D --> P[(PostgreSQL with RLS)]
  N --> V[Analytics views]
  V --> D
  X[Future Strava webhook / sync worker] -.-> D
  S --> L[Redacted logs and error monitoring]
```

Server components handle initial reads; client components handle interactive charts and forms. Server actions handle internal mutations; route handlers handle CSV uploads, exports and future external callbacks. Domain services own business rules. User-scoped database clients enforce RLS; privileged clients are isolated to narrowly scoped administrative operations. Start with SQL aggregates, not stored counters, to prevent drift.

### Suggested repository structure
```text
app/
  (public)/
  (auth)/
  (dashboard)/
    dashboard/
    shoes/[id]/
    activities/
    analytics/
    settings/
  api/imports/activities/route.ts
  api/exports/route.ts
  auth/callback/route.ts
components/
  ui/
  shoes/
  activities/
  analytics/
features/
  shoes/
  activities/
  analytics/
  imports/
lib/
  supabase/
  validation/
  units/
  auth/
supabase/
  migrations/
  seed.sql
  tests/
tests/e2e/
docs/
.github/workflows/
Product.md
Plans.md
README.md
.env.example
```

## Phase 0 — Define scope and design (1–2 days)
- [ ] Confirm MVP requirements FR-01–FR-10 and defer P1/P2 features.
- [ ] Sketch desktop/mobile navigation, dashboard, shoe detail and import workflow.
- [ ] Create GitHub repository, issues and milestones; add Product.md and Plans.md.
- [ ] Record architecture decisions (ADR-001 stack, ADR-002 distance units, ADR-003 import identity).
- [ ] Define synthetic demo dataset and test users.

**Exit:** MVP scope and wireframes agreed; backlog ordered by dependency.

## Phase 1 — Project and environment setup (1–2 days)
```bash
pnpm create next-app@latest running-shoe-analytics --ts --tailwind --eslint --app --use-pnpm
cd running-shoe-analytics
pnpm add @supabase/supabase-js @supabase/ssr zod recharts
pnpm add -D supabase vitest @testing-library/react @testing-library/jest-dom @playwright/test prettier
pnpm exec supabase init
pnpm exec supabase start
```
Docker must be running for local Supabase. Follow the installed Next.js/Supabase version documentation for session refresh conventions and key names.
- [ ] Configure TypeScript strict mode, lint, formatting and scripts for typecheck/test/build.
- [ ] Add `.env.example` with `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (or supported local anon key); keep privileged keys server-only and out of Git.
- [ ] Create browser/server Supabase clients and separate local, staging and production environments.
- [ ] Initialize UI primitives and design tokens; create app shell.
- [ ] Add CI workflow for frozen-lockfile install, lint, typecheck, unit tests and build.

**Exit:** Fresh clone runs locally; CI passes; no secrets committed.

## Phase 2 — Database and authorization (3–4 days)
Create versioned SQL migrations using `pnpm exec supabase migration new <name>` and test with `pnpm exec supabase db reset` (local only).

| Table | Key fields and constraints |
|---|---|
| profiles | id UUID PK referencing auth.users, units, timezone, created_at |
| shoes | id UUID PK, user_id, brand, model, nickname, purchase_date, price_minor nullable >=0, currency, initial_distance_m >=0, target_distance_m nullable >0, retired_at, created_at, updated_at |
| activities | id UUID PK, user_id, shoe_id nullable, started_at, distance_m >0, moving_duration_s nullable >0, activity_type, source, external_id nullable, import_batch_id nullable, created_at, updated_at |
| import_batches | id UUID PK, user_id, file_hash, status, row_counts, created_at; unique(user_id,file_hash) |
| integration_connections (P1) | user_id, provider, provider_account_id, encrypted tokens, expiry, sync cursor; inaccessible to browser |

```mermaid
erDiagram
  PROFILES ||--o{ SHOES : owns
  PROFILES ||--o{ ACTIVITIES : logs
  SHOES o|--o{ ACTIVITIES : assigned_to
  PROFILES ||--o{ IMPORT_BATCHES : creates
  IMPORT_BATCHES o|--o{ ACTIVITIES : imports
```
- [ ] Add foreign keys and indexes on (user_id, started_at), (user_id, shoe_id), and unique external activity identity (user_id, source, external_id) when external_id exists.
- [ ] Add unique (user_id,id) on shoes and import_batches; use composite foreign keys from activities to prevent cross-owner assignment even if application validation fails.
- [ ] Enable RLS on all user tables; restrict select/insert/update/delete to auth.uid() = user_id (profiles use id). Test both USING and WITH CHECK conditions.
- [ ] Ensure aggregate views use invoker security or user-scoped queries; do not expose privileged functions.
- [ ] Implement profile provisioning and account deletion cascade; use archive rather than deleting shoes with activity history.
- [ ] Generate TypeScript database types and seed synthetic data.

**Exit:** Migration reset succeeds; two-user isolation tests pass, including cross-user foreign-key attacks.

## Phase 3 — Authentication and onboarding (2–3 days)
- [ ] Implement signup, login, logout, email verification and password recovery using Supabase Auth.
- [ ] Implement server-side session checks and protected routes; do not rely on UI redirects alone.
- [ ] Validate redirect destinations and configure allowed callback URLs.
- [ ] Build onboarding: units, first shoe, first run; allow skip and resume.
- [ ] Add loading, error and empty states.

**Exit:** FR-01 passes; anonymous and cross-account access rejected; onboarding works end-to-end.

## Phase 4 — Shoe and activity domain services (3–5 days)
- [ ] Define Zod schemas, DTOs and typed service errors.
- [ ] Implement list/create/update/retire/reactivate shoe operations.
- [ ] Implement activity CRUD, pagination, filters and shoe assignment/reassignment.
- [ ] Validate ownership, distance, duration, currency, dates and eligible activity types.
- [ ] Convert display units at input/output boundaries; use canonical stored units.
- [ ] Implement cache revalidation after mutations; no duplicated mileage counters.
- [ ] Unit-test validation and service behavior; integration-test database constraints.

### Internal operation contracts
| Operation | Input | Output |
|---|---|---|
| create/update shoe | ShoeInput, optional ID | Shoe or typed error |
| list shoes | status, pagination | Shoe summaries |
| create/update activity | ActivityInput, optional ID | Activity or typed error |
| list activities | date range, shoe, cursor | Paginated activities |
| assign shoe | activity ID, shoe ID or null | Updated activity |
| get analytics | date range, optional shoe ID | Typed aggregates |

**Exit:** FR-02 and FR-03 service behavior verified, including reassignment and deletion.

## Phase 5 — Core frontend views (4–5 days)
Build in dependency order:
- [ ] App shell: responsive navigation, page headers, breadcrumbs where useful, error boundaries.
- [ ] Shoes list: cards/table, active/retired filters, add/edit form, empty state.
- [ ] Shoe detail: purchase information, target progress, activity history, archive action.
- [ ] Activities list: pagination, filters, manual entry, edit/delete, unassigned filter and assignment control.
- [ ] Settings: unit preferences and account controls shell.
- [ ] Add skeletons, accessible dialogs, validation messages, confirmation for destructive actions and keyboard navigation.

**Exit:** A runner can complete the full manual shoe/activity workflow on mobile and desktop.

## Phase 6 — Analytics engine and dashboard (3–5 days)
- [ ] Implement pure functions for unit conversions, target progress, remaining distance, cost per distance and weighted pace.
- [ ] Implement user-scoped SQL aggregates for lifetime shoe mileage and period-based activity trends.
- [ ] Handle null price/target, zero mileage, mixed currencies, unassigned runs and retired shoes explicitly.
- [ ] Dashboard: active shoe count, tracked distance, unassigned count, rotation chart, near-target reminders, recent activity.
- [ ] Analytics view: date filters, mileage trend, rotation share and cost comparison; provide accessible data tables.
- [ ] Shoe detail: reuse analytics functions and charts.
- [ ] Test baseline mileage, reassignment, deletion, boundary dates and over-target values; benchmark with synthetic data (e.g. 10,000 activities per test user).

**Exit:** FR-05–FR-08 and FR-10 pass; calculations reconcile against seeded expected results.

## Phase 7 — CSV ingestion and data portability (3–4 days)
- [ ] Publish CSV template: external_id (optional), started_at (ISO 8601 with offset), distance, distance_unit, moving_duration_s (optional), activity_type, shoe_id (optional).
- [ ] Use a maintained CSV parser; validate file size/row limits, encoding and column schema; do not split on commas manually.
- [ ] Build upload → preview → validation → confirmation → result UI.
- [ ] Server revalidates confirmed data, hashes file, records batch and inserts valid rows transactionally. Same file hash is idempotent; stable external IDs deduplicate across files. Without stable IDs, flag likely duplicates for user review rather than silently discarding legitimate runs.
- [ ] Return row-level errors and import counts; support retry of corrected files.
- [ ] Implement authenticated CSV exports with spreadsheet formula-injection protection.
- [ ] Implement confirmed account deletion using a narrowly scoped server-only admin operation after verifying current identity; clear session and document backup retention.

**Exit:** FR-04 and FR-09 pass; duplicate, malformed, oversized and unauthorized imports tested.

## Phase 8 — Testing, security and quality gates (3–5 days)
| Test layer | Coverage |
|---|---|
| Unit | Analytics formulas, validation, units, import normalization |
| Integration | CRUD, transactions, constraints, RLS, import idempotency |
| Component | Forms, filters, charts, empty/error states |
| E2E | Signup/login, add shoe/run, reassign, import, analytics, export/delete |
| Security | Cross-account IDs, anonymous requests, invalid payloads, secret exposure, unsafe redirects |
| Performance | Seeded data, query plans, p95 latency, pagination |
| Accessibility | Keyboard, focus, labels, contrast, chart alternatives |

- [ ] Add database tests and Playwright to CI using isolated local Supabase and test users.
- [ ] Rate-limit sensitive endpoints and bound upload resources; review dependency vulnerabilities.
- [ ] Review session security, authorization, data retention and redacted logging.
- [ ] Fix release-blocking defects and record actual test/benchmark results.

**Exit:** Critical flows pass; no known critical security defects; documented limitations and measured performance.

## Phase 9 — Deployment and portfolio launch (2–3 days)
- [ ] Create staging and production Supabase projects and Vercel deployments; configure environment variables and auth redirects separately.
- [ ] Apply reviewed migrations to staging, run smoke tests, then production; use backups and forward-fix/rollback procedures appropriate to migration risk.
- [ ] Enable monitoring, error reporting and budget alerts where supported; test alert delivery.
- [ ] Add privacy notice, terms appropriate to beta, feedback link and support contact.
- [ ] Provide synthetic demo data or isolated demo mode; never publish personal activity data or shared privileged credentials.
- [ ] Document setup, architecture, ERD, ADRs, API contracts, test results, screenshots and known limitations in README/docs.
- [ ] Invite beta testers and measure activation, repeat use and import reliability.

**Exit:** Public demo works, production smoke tests pass, Product.md release definition satisfied.

## Phase 10 — Strava integration (P1; 1–2+ weeks, approval dependent)
- [ ] Review current API terms, approval requirements, rate limits, permitted data display/processing and deletion obligations before writing integration code.
- [ ] Register application; implement OAuth state verification and server-side token exchange/refresh with encrypted storage and restricted access.
- [ ] Implement provider adapter, initial backfill, incremental sync, stable provider IDs and retry/backoff.
- [ ] Add sync job state and checkpointing; use a durable queue/worker only when execution limits or load justify it.
- [ ] Handle webhook verification and activity updates/deletions if supported; process asynchronously and idempotently.
- [ ] Add connect/disconnect UI, sync status, error recovery and consent/deletion flows.
- [ ] Test with mocks and approved accounts; release only when compliant. Preserve CSV/manual fallback.

## Phase 11 — Advanced analytics and commercialization (P1/P2)
- [ ] Add projected mileage-target dates with transparent lookback and minimum data requirements.
- [ ] Add comparable-run performance views with sample sizes and contextual filters; avoid causal or medical claims.
- [ ] Add rule-based shoe suggestions and configurable notifications; validate with beta feedback.
- [ ] Evaluate paid feature demand before implementing Stripe Checkout, customer portal, verified idempotent webhooks and server-enforced entitlements.
- [ ] Consider licensed shoe catalog, coach accounts and mobile app only after demand is demonstrated.

## 4. Suggested milestone schedule
| Milestone | Target | Outcome |
|---|---|---|
| Foundation | Week 1 | Repo, architecture, schema, auth |
| Core tracking | Week 2 | Shoe and activity CRUD + views |
| Insights | Week 3 | Analytics and dashboard |
| Portability | Week 4 | CSV import/export and settings |
| Release | Weeks 5–6 | Security, testing, deployment, documentation |
| Expansion | After MVP | Strava and validated premium features |

## 5. Definition of done for each issue
Acceptance criteria met; input validation and authorization reviewed; tests added; lint/typecheck/build pass; responsive/accessibility states considered; migrations and documentation updated where relevant; no secrets or personal data committed. Record actual results rather than inventing metrics.

## 6. First implementation ticket
**Title:** Bootstrap Next.js and local Supabase. **Dependencies:** Docker, Node.js supported by selected Next.js release, pnpm, Git. **Deliverables:** repository, app shell, local Supabase, environment example, README setup commands, CI checks. **Acceptance:** another developer can clone, install, start the local database and app, and run all checks successfully. No external integration required.
