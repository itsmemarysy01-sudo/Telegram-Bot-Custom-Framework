# Telegram Bot Custom Framework

**Setup plan and technical documentation**  
Version: 1.0  
Document date: 4 December 2026  
Project type: Lightweight, serverless, modular Telegram bot framework  
Development device: Android phone using Chrome and GitHub Codespaces  
Production runtime: Vercel Functions  
Database: Neon PostgreSQL

## 1. Project purpose

Build a reusable Telegram bot framework that can support different bot use
cases through configurable menus and reusable TypeScript handlers. The first
release is a modular monolith: one Fastify application, one PostgreSQL database,
and clearly separated feature modules.

The owner develops and manages the project from an Android phone. The deployed
application runs in the cloud and does not depend on the phone remaining online.

## 2. Agreed technology decisions

| Area | Decision |
|---|---|
| Language | TypeScript |
| Runtime | Node.js 26.x LTS |
| HTTP framework | Fastify |
| Validation | Zod at application boundaries |
| Telegram transport | Telegram Bot API over HTTPS webhooks |
| Database | Neon PostgreSQL |
| Database driver | `pg` with Neon pooled connection string |
| Migrations | SQL migrations using `node-pg-migrate` |
| Hosting | Vercel Functions |
| Source control | Private GitHub repository |
| Development | GitHub Codespaces in Android Chrome |
| Menu model | Hybrid: JSONB configuration plus TypeScript handlers |
| Admin interface | Telegram-only for routine bot administration |
| Job processing | PostgreSQL jobs table plus scheduled HTTP dispatch |
| Architecture | Modular monolith; no microservices or permanent worker |

**Runtime note:** Use Node 26.x, not Node 20. Node 20 reached end-of-life in
March 2026. Vercel announced Node 26 LTS availability on 29 October 2026.
See the official references in `docs/14-decisions-and-glossary.md`.

## 3. Documentation map

| Document | Purpose |
|---|---|
| `docs/01-architecture.md` | System boundaries and request flows |
| `docs/02-mobile-dev-setup.md` | GitHub, Codespaces and Android setup |
| `docs/03-project-structure.md` | Repository layout and module responsibilities |
| `docs/04-database.md` | PostgreSQL tables, indexes and migrations |
| `docs/05-webhook-and-routing.md` | Webhook security, deduplication and routing |
| `docs/06-hybrid-menu-system.md` | JSON menus, navigation and handler registry |
| `docs/07-feature-modules.md` | Orders, forms, feedback, content and admin roles |
| `docs/08-jobs-broadcasts.md` | Scheduled jobs, retries and broadcasts |
| `docs/09-security-privacy.md` | Secrets, permissions and user-data handling |
| `docs/10-testing-acceptance.md` | Test strategy and acceptance checklist |
| `docs/11-deployment-runbook.md` | Neon, Vercel and Telegram deployment |
| `docs/12-operations.md` | Monitoring, backups and recovery |
| `docs/13-roadmap.md` | Beginner-friendly implementation sequence |
| `docs/14-decisions-and-glossary.md` | Architecture decisions, limitations and terms |

## 4. System at a glance

```mermaid
flowchart TD
    TG[Telegram users] --> API[Telegram Bot API]
    API --> WH[Fastify webhook on Vercel]
    WH --> AUTH[Secret validation and Zod validation]
    AUTH --> DEDUP[PostgreSQL update deduplication]
    DEDUP --> ROUTER[Command and callback router]
    ROUTER --> CORE[Core framework and handler registry]
    CORE --> MOD[Menus, forms, orders, feedback, content, admin]
    MOD <--> DB[(Neon PostgreSQL)]
    CRON[Vercel Cron] --> JOB[Protected job-dispatch route]
    JOB <--> DB
    JOB --> DEL[Telegram delivery adapter]
    DEL --> API
    DEV[Android + Chrome] --> CS[GitHub Codespaces]
    CS --> GH[Private GitHub repository]
    GH --> VERCEL[Vercel deployment]
```

## 5. Setup sequence

1. Create a private GitHub repository named `telegram-bot-framework`.
2. Open a Codespace from that repository using Android Chrome.
3. Select Node 26.x and verify `node -v` and `npm -v`.
4. Create the TypeScript/Fastify skeleton and health endpoint.
5. Create a Neon PostgreSQL project and configure pooled and direct URLs.
6. Add SQL migrations and test database connectivity.
7. Create the Telegram bot with BotFather and store its token in secrets.
8. Implement webhook authentication, update validation and deduplication.
9. Build command routing, callback routing and the hybrid menu engine.
10. Add feature modules, admin authorization and durable jobs.
11. Test failure paths and configure Vercel deployment and Cron.
12. Register the production webhook and run the acceptance checklist.

Follow `docs/13-roadmap.md` for phase-by-phase completion criteria.

## 6. Environment variables

Create `.env.example` with placeholders only. Never commit a real `.env` file.

```dotenv
NODE_ENV=development
LOG_LEVEL=info

TELEGRAM_BOT_TOKEN=replace_me
TELEGRAM_WEBHOOK_SECRET=replace_with_random_secret
TELEGRAM_WEBHOOK_URL=https://your-project.vercel.app/telegram/webhook

DATABASE_URL=postgresql://pooled_connection_string
MIGRATION_DATABASE_URL=postgresql://direct_connection_string

ADMIN_TELEGRAM_IDS=123456789
CRON_SECRET=replace_with_random_secret

FORM_SESSION_TTL_HOURS=24
JOB_BATCH_SIZE=10
BROADCAST_BATCH_SIZE=20
BROADCAST_RATE_PER_SEC=20
BOT_TIMEZONE=Asia/Manila
```

The example values are placeholders. Store the real values in Codespaces
secrets for local development and Vercel environment settings for deployment.

## 7. Scope boundary

The first version deliberately excludes Kubernetes, microservices, Redis,
Kafka, a permanent worker process, a separate web admin panel, and enterprise
observability infrastructure. Those are not required for the initial feature
set. Security, backups, structured logs, idempotency, and failure recovery are
still required.

## 8. Definition of done

The initial framework is ready when:

- Telegram updates reach the HTTPS webhook.
- Invalid webhook secrets are rejected.
- Duplicate update IDs do not repeat business actions.
- Menus load from JSONB configuration.
- Registered TypeScript handlers execute the configured actions.
- Nested navigation works and callbacks are validated.
- Orders and submissions persist in PostgreSQL.
- Only authorized admins can execute privileged actions.
- Jobs are claimed safely, retried and recover stale RUNNING records.
- Deployment, rollback, backup and privacy procedures are documented.

## 9. Important operational limitation

Vercel Cron on the Hobby plan is limited to once-per-day scheduling with
hour-level precision. Vercel Pro supports minute-level scheduling. Therefore,
Hobby is suitable for learning and low-frequency personal tests, but not for
reliable near-real-time scheduled publishing or frequent queue dispatch. Check
current plan limits and pricing before production use.


---

# 01 — Architecture

## 1. Architecture objective

Deliver a lightweight, reusable Telegram bot framework that one developer can
build and maintain from Android. The application should be cloud-hosted and
must not require a continuously running personal device.

Use a **modular monolith**. This means one deployable Fastify application with
separate modules for menus, commands, orders, forms, feedback, content and
administration. Modules share one PostgreSQL database and common core services.

## 2. Runtime components

| Component | Responsibility |
|---|---|
| Telegram | User messages, callback queries and bot delivery |
| Vercel | Executes the Fastify application as a serverless function |
| Neon | Persistent PostgreSQL database |
| GitHub | Source control and deployment source |
| Codespaces | Browser-based development computer |
| Vercel Cron | Calls protected job-dispatch route on a schedule |

Vercel currently documents native Fastify deployment. Its Fastify application
is deployed as a Vercel Function; the supported entrypoint names include
`src/index.ts`. The application must respect Vercel Function execution limits.

## 3. Main request flow

```mermaid
sequenceDiagram
    participant U as Telegram user
    participant T as Telegram
    participant V as Vercel / Fastify
    participant D as Neon PostgreSQL
    participant H as Handler registry
    U->>T: Send command or press button
    T->>V: HTTPS webhook POST
    V->>V: Verify secret and validate update
    V->>D: Insert update using unique update_id
    D-->>V: New or duplicate update
    V->>H: Route new update
    H->>D: Read/write feature data
    H->>T: Send reply through Bot API
    V-->>T: Return successful HTTP response
```

The exact processing policy is:

1. Verify the Telegram webhook secret before doing business work.
2. Validate the update shape and required fields.
3. Insert the update into `processed_updates` using Telegram `update_id` as
   a unique key. Record it before acknowledging successful receipt.
4. If it is new, process it within the request's execution budget. Mark the
   update completed after the durable business action is committed.
5. If it is a duplicate already completed, do not repeat the side effect.
6. If processing cannot finish, retain its status and error details so a
   controlled retry/recovery path can handle it. Do not silently discard it.

For longer work (broadcasts, scheduled posts, bulk operations), create a
separate durable job in PostgreSQL and return after that job is committed.
Do not rely on unawaited work continuing after the HTTP response.

## 4. Request routes

| Method | Path | Purpose | Protection |
|---|---|---|---|
| GET | `/health` | Basic liveness response | Public, no secrets in response |
| POST | `/telegram/webhook` | Telegram updates | Telegram secret header |
| POST | `/internal/jobs/dispatch` | Claim and process due jobs | `CRON_SECRET` bearer token |

Do not expose internal diagnostics, database details or environment values
from `/health`.

## 5. Module boundaries

- `core`: lifecycle, context, router and registry contracts.
- `telegram`: Bot API client, keyboards and delivery adapter.
- `menus`: JSONB menu loading, validation, navigation and versioning.
- `commands`: command definitions and handlers.
- `forms`: form definitions, sessions, validation and submissions.
- `orders`: order creation and state transitions.
- `feedback`: feedback collection and moderation view.
- `content`: submissions and moderation state.
- `admin`: identity, roles, permissions and audit records.
- `jobs`: claiming, retries, scheduling and delivery.
- `database`: connection pool and repository/query helpers.

Feature modules must not call Telegram directly. They should use the delivery
adapter or context methods, which centralize API error handling.

## 6. Serverless design rules

- No in-memory session is authoritative; persist sessions in PostgreSQL.
- No permanent worker or process-local scheduler.
- Keep each request and job batch bounded by execution time and item count.
- Reuse a small database pool per function instance and use Neon's pooled URL.
- Do not store important state in process memory; instances can be recycled.
- Make side effects idempotent because webhook and scheduled invocations can
  be repeated.
- Use database transactions for claims and multi-table state transitions.

## 7. Scaling boundary

The PostgreSQL jobs table is sufficient for the initial small framework. Move
only when measured workload requires it. Consider a managed durable queue or
workflow service when broadcasts need high fan-out, parallel consumers,
independent retry policies or execution beyond the practical limits of one
scheduled function. Do not add distributed infrastructure pre-emptively.


---

# 02 — Android and Codespaces setup

## 1. Goal

Use an Android phone as the interface to a cloud development computer. The
phone does not host the production bot and does not need Termux for deployment.

## 2. Accounts to prepare

- GitHub account: https://github.com/signup
- Vercel account: https://vercel.com/signup
- Neon account: https://neon.tech/
- Telegram account and BotFather access: https://t.me/BotFather

Create accounts as needed. Do not paste tokens or passwords into chat messages,
GitHub issues, README files or source code.

## 3. Create the GitHub repository

1. Sign in to GitHub in Chrome.
2. Create a repository named `telegram-bot-framework`.
3. Set visibility to **Private**.
4. Initialize it with a README.
5. Create the repository.

## 4. Create a Codespace

1. Open the repository.
2. Tap **Code** and choose **Codespaces**.
3. Select **Create codespace on main**.
4. Wait for the browser editor and terminal to load.
5. Use landscape mode if the Android screen is too narrow.

Codespaces is your development environment. Stopping the Codespace does not
stop the deployed Vercel application.

## 5. Select Node.js 26 LTS

The project baseline is Node 26.x. Node 20 is end-of-life as of March 2026.
Vercel announced Node 26 LTS availability in October 2026.

In the Codespaces terminal, check:

```bash
node -v
npm -v
git --version
```

If Node is not version 26, use the installed Node Version Manager when
available:

```bash
nvm install 26
nvm use 26
node -v
```

Create `.nvmrc` containing:

```text
26
```

Pin the runtime in `package.json`:

```json
{
  "engines": {
    "node": "26.x"
  }
}
```

If `nvm` is unavailable in the Codespace, report the environment's `node -v`
output and use the Codespaces configuration to select a Node 26 image. Do not
silently continue on an unsupported runtime.

## 6. Create the initial project

In the repository terminal:

```bash
npm init -y
npm install fastify pg zod dotenv
npm install -D typescript tsx @types/node @types/pg
npm install -D vitest node-pg-migrate
npx tsc --init
```

The application uses Node's built-in `fetch` for Telegram Bot API calls in the
first version. This avoids adding a separate Telegram SDK dependency. A small
`src/telegram/client.ts` wrapper will centralize methods, timeouts and retries.

## 7. First scripts

Add scripts to `package.json` after TypeScript setup:

```json
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc -p tsconfig.json",
    "start": "node dist/index.js",
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

The final `tsconfig.json` must compile `src` to `dist`, use strict type
checking, and target a Node-compatible ECMAScript version. Do not paste a
second full `package.json` over the one generated by npm; merge the scripts and
engine fields into it.

## 8. Configure Git safely

Create `.gitignore`:

```gitignore
node_modules/
dist/
.env
.env.*
!.env.example
.vercel/
coverage/
*.log
```

Create `.env.example` with placeholder values only. Never create a committed
`.env` containing real credentials.

Commit the foundation:

```bash
git add .
git commit -m "chore: initialize bot framework"
git push origin main
```

## 9. Android workflow tips

- Use Chrome's desktop-site option when the Codespaces UI is cramped.
- Keep code lines short and use the terminal's split or full-screen view.
- Save frequently; commit a working milestone before changing architecture.
- Do not rely on a Codespace's local filesystem as the only copy of work.
  Push commits to the private GitHub repository.
- Codespaces may stop due to idle or usage policies. That does not affect the
  production Vercel deployment.


---

# 03 — Project structure

## 1. Recommended repository layout

```text
telegram-bot-framework/
|
|-- src/
|   |-- index.ts
|   |-- app.ts
|   |
|   |-- config/
|   |   |-- env.ts
|   |   `-- settings.ts
|   |
|   |-- core/
|   |   |-- bot-context.ts
|   |   |-- update-router.ts
|   |   |-- handler-registry.ts
|   |   `-- errors.ts
|   |
|   |-- telegram/
|   |   |-- client.ts
|   |   |-- delivery.ts
|   |   |-- keyboards.ts
|   |   `-- update-normalizer.ts
|   |
|   |-- modules/
|   |   |-- users/
|   |   |-- menus/
|   |   |-- commands/
|   |   |-- forms/
|   |   |-- orders/
|   |   |-- feedback/
|   |   |-- content/
|   |   `-- admin/
|   |
|   |-- database/
|   |   |-- pool.ts
|   |   |-- transaction.ts
|   |   `-- repositories/
|   |
|   |-- jobs/
|   |   |-- dispatcher.ts
|   |   |-- job-repository.ts
|   |   `-- retry-policy.ts
|   |
|   `-- utils/
|       |-- logger.ts
|       `-- time.ts
|
|-- migrations/
|-- tests/
|   |-- unit/
|   |-- integration/
|   `-- fixtures/
|
|-- docs/
|-- .env.example
|-- .gitignore
|-- .nvmrc
|-- package.json
|-- package-lock.json
|-- tsconfig.json
|-- vercel.json
`-- README.md
```

## 2. Entrypoints

- `src/index.ts`: Vercel-detected Fastify entrypoint and local process entry.
- `src/app.ts`: builds the Fastify instance and registers routes/plugins.
- `src/config/env.ts`: validates environment variables at startup.
- `src/core/update-router.ts`: routes normalized Telegram updates.

Vercel's Fastify guide lists `src/index.ts` as a supported entrypoint and
deploys the Fastify app as a Vercel Function. Use the current Vercel Fastify
guide rather than hand-building an Express-style adapter.

## 3. Folder responsibilities

| Folder | Responsibility | Must not contain |
|---|---|---|
| `config` | Parse and validate environment/config | Business workflows |
| `core` | Context, routing and handler contracts | SQL details |
| `telegram` | Telegram API and keyboard conversion | Order business rules |
| `modules` | Feature-specific business logic | Runtime secrets |
| `database` | Pool, transactions and repository queries | Telegram UI layout |
| `jobs` | Durable jobs and dispatch policy | Long-running daemon |
| `utils` | Small shared utilities | Unrelated business modules |
| `migrations` | Versioned schema changes | Ad-hoc production edits |
| `tests` | Unit and integration tests | Production credentials |

## 4. Module contract

Each feature module should expose a small registration function and keep its
implementation private. Example conceptual contract:

```typescript
export interface BotModule {
  name: string;
  register(context: ModuleContext): void;
}
```

The core application loads a fixed list of modules during startup. Do not
allow database configuration to import a module or evaluate source code.

## 5. Import direction

Preferred dependency direction:

```text
Fastify routes
     |
     v
Core router and context
     |
     v
Feature modules
     |
     +----> Repositories / database
     |
     +----> Telegram delivery adapter
```

Database repositories should not import feature modules. The Telegram client
should not know about orders, forms or admin roles. This keeps the framework
testable and makes features easier to change.


---

# 04 — Database design

## 1. Database strategy

Use managed PostgreSQL on Neon. PostgreSQL is the source of truth for users,
menu configuration, form sessions, orders, permissions, jobs and audit history.
The application must be able to restart or scale to another function instance
without losing important state.

Use two connection strings:

- `DATABASE_URL`: Neon **pooled** connection string for Vercel request traffic.
- `MIGRATION_DATABASE_URL`: Neon **direct** connection string for schema
  migrations and tools that need a persistent database session.

Neon documents pooled connections (hostname contains `-pooler`) for serverless
and connection-per-request applications. Direct connections are appropriate
for migrations and backup tools. Do not use the direct connection for every
webhook request.

## 2. Table catalogue

The following is the proposed initial logical schema. Column types and exact
SQL are established by versioned migrations.

| Table | Purpose | Important constraints |
|---|---|---|
| `telegram_users` | Telegram identity and basic profile | Unique Telegram user ID |
| `processed_updates` | Durable update inbox and deduplication | Unique Telegram `update_id` |
| `menus` | Versioned JSONB menu definitions | Unique menu key + version |
| `bot_settings` | Key/value bot settings | Unique setting key |
| `user_sessions` | Current navigation/conversation state | User/chat key and expiry index |
| `forms` | Form definition and version | Unique form key + version |
| `form_sessions` | In-progress form responses | Status and expiry index |
| `form_submissions` | Completed submissions | Form/user/time indexes |
| `orders` | Customer orders and current status | Unique order reference/idempotency key |
| `order_events` | Order status/event history | Order and creation-time index |
| `feedback` | User feedback entries | User and creation-time index |
| `content_submissions` | User-generated content and moderation state | Status and creation-time index |
| `admin_users` | Telegram IDs assigned to admin roles | Unique Telegram user ID |
| `admin_roles` | Named roles such as owner/admin/moderator | Unique role key |
| `admin_role_permissions` | Permissions assigned to roles | Unique role/permission pair |
| `broadcasts` | Broadcast campaign definition | Status and schedule indexes |
| `broadcast_recipients` | Per-recipient broadcast outcome | Unique campaign/user pair |
| `jobs` | Scheduled and retryable tasks | Unique idempotency key where applicable |
| `audit_logs` | Sensitive admin activity history | Actor/action/time indexes |

The database design can add tables later when a real feature requires them.
Do not create speculative tables solely to make the schema look larger.

## 3. Important data rules

### Telegram users

Store the Telegram numeric user ID as `BIGINT` or a safe string representation.
Do not use a JavaScript 32-bit integer. Track first-seen and last-seen times.
Store only profile fields needed by the bot.

### Processed updates

Store:

- Telegram `update_id` (unique)
- update type
- JSONB payload (limit retention and avoid unnecessary personal data)
- status (`RECEIVED`, `PROCESSING`, `COMPLETED`, `FAILED`)
- attempt count, received time, processed time and last error

A duplicate `update_id` must not repeat a completed business action. Use a
unique constraint, not only an in-memory check.

### Menus and forms

Store menu and form configurations as JSONB. Keep a version number and active
flag. Validate every loaded configuration with Zod before rendering it.

### Orders

Use an order reference and idempotency key. Record status changes as
`order_events`; do not silently overwrite important history.

### Jobs

Recommended fields include:

- `id`, `type`, `payload` (JSONB), `status`
- `run_at`, `next_run_at`, `attempts`, `max_attempts`
- `locked_at`, `locked_by`, `completed_at`
- `idempotency_key`, `last_error`, `created_at`, `updated_at`

Allowed statuses: `PENDING`, `RUNNING`, `COMPLETED`, `FAILED`, `CANCELLED`.

## 4. Indexes and constraints

Create indexes for common queries:

- `processed_updates(update_id)` unique
- `processed_updates(status, received_at)`
- `jobs(status, next_run_at)`
- `form_sessions(status, expires_at)`
- `orders(user_id, created_at)`
- `broadcast_recipients(broadcast_id, status)`
- `content_submissions(status, created_at)`
- `audit_logs(actor_user_id, created_at)`

Use foreign keys between users, submissions, orders, events, broadcasts and
recipients. Add check constraints for finite status values and nonnegative
attempt counts. Prefer `timestamptz` for times and store timestamps in UTC.

## 5. Migrations

All schema changes must be committed as migration files.

1. Create a migration with a descriptive, ordered filename.
2. Test it against a development database.
3. Check both `up` and `down` behavior where rollback is safe.
4. Back up production before risky schema changes.
5. Apply production migrations as a controlled deployment step.
6. Never manually change production tables without recording a migration.

Use `node-pg-migrate` or an equivalent lightweight migration tool. Migrations
use `MIGRATION_DATABASE_URL` (direct Neon endpoint). Runtime requests use the
pooled `DATABASE_URL`.

## 6. Transactions

Use a database transaction for operations that must succeed together, such as:

- insert order + insert initial order event
- claim job + record lease metadata
- create broadcast + create recipient rows in chunks
- record form submission + mark form session completed
- insert update + durable business-state change where required

Do not perform a slow Telegram network request while holding a database
transaction open. Persist the intent, commit, call Telegram, then record the
outcome in a second transaction.

## 7. Pool handling

Create a small reusable `pg.Pool` at module scope so warm function instances
can reuse connections. Configure conservative pool size, connection timeout,
statement timeout and idle timeout. Handle pool errors and close connections
only where the runtime lifecycle requires it. Never create an unbounded pool
per request.

Neon's pooled endpoint runs through PgBouncer in transaction mode. Avoid
session-dependent SQL features on the pooled runtime connection. Use the
migration/direct connection for features that require a continuous session.


---

# 05 — Telegram webhook and update routing

## 1. Webhook endpoint

Production endpoint:

```text
https://YOUR-PROJECT.vercel.app/telegram/webhook
```

Telegram sends HTTPS POST requests containing JSON updates. The webhook must
verify the `X-Telegram-Bot-Api-Secret-Token` header using
`TELEGRAM_WEBHOOK_SECRET` before processing the body.

## 2. Update types

Start with only the update types required by the first release:

- `message`
- `callback_query`
- `my_chat_member`

Add more types only when implementing a feature that needs them. Configure
`allowed_updates` explicitly when calling `setWebhook`.

## 3. Processing lifecycle

1. Accept POST only on the webhook route.
2. Compare the secret header using a constant-time comparison where practical.
3. Reject missing or invalid secret with HTTP 401/403.
4. Validate the body with Zod and reject malformed updates.
5. Extract Telegram `update_id` and insert into `processed_updates` with a
   unique constraint.
6. If an existing completed record is found, return success without repeating
   the side effect.
7. Route a new update to the message or callback pipeline.
8. Persist business state and any resulting job before success acknowledgement.
9. Record completion or retry state and return a 2xx response when accepted.

Telegram retries webhook delivery after unsuccessful responses. The database
unique key is therefore the final protection against duplicate processing.

## 4. Router order

Message pipeline:

1. Normalize update.
2. Identify Telegram user/chat.
3. Upsert user profile.
4. Check admin authorization if command is privileged.
5. Route recognized slash command.
6. Otherwise check active form/session state.
7. Otherwise invoke a registered message handler or fallback response.

Callback pipeline:

1. Normalize callback query.
2. Answer the callback query promptly so Telegram's loading indicator stops.
3. Validate callback payload format and size.
4. Verify user/chat context and any required permission.
5. Resolve the action through the fixed handler registry.
6. Execute the handler and edit/send the response.

## 5. Callback data limit

Telegram inline keyboard `callback_data` is limited to 1–64 bytes. Do not put
full JSON objects, user-provided text or large payloads into callback data.
Use a compact action key and a short reference, then load trusted state from
PostgreSQL. Validate every identifier and verify that the action belongs to
the current user/chat/session.

Example format:

```text
m:main:orders
f:12:next
act:order.confirm:8f3a
```

Keep each value comfortably below the platform limit.

## 6. Handler registry

The router must only invoke handlers registered in TypeScript. A database
record may select a registered action key, but it must never supply JavaScript
source, a module path or an expression to evaluate.

Unknown actions should return a safe fallback and generate a structured
warning. They must not cause a dynamic import or arbitrary code execution.

## 7. Error policy

- Invalid webhook secret: reject immediately; do not log the secret.
- Invalid payload: record a sanitized warning and reject.
- Duplicate completed update: return success; do not repeat the action.
- Transient database/API error: retain retryable state and use bounded retry.
- Permanent business validation error: tell the user what input is needed.
- Unknown internal error: log a correlation/update ID, not credentials or
  unnecessary personal data.

## 8. Telegram API client

Use a central `telegram/client.ts` wrapper around Node `fetch`:

- request timeout via `AbortSignal.timeout()` or an equivalent abort controller
- JSON request/response validation
- detect Telegram `{ ok: false }` responses
- recognize HTTP 429 and `retry_after`
- retry only safe/retryable operations with bounded exponential backoff
- never log the bot token embedded in the API URL

Be careful when retrying send operations: a network timeout can leave delivery
outcome uncertain. Use application-level delivery records and avoid blind
retries that might duplicate important messages.


---

# 06 — Hybrid menu and handler system

## 1. Design objective

Use JSONB for editable presentation and navigation configuration. Use
TypeScript for actual behavior. The framework combines them at runtime.

- JSON configuration describes menu titles, button labels, row layout,
  navigation targets and registered action identifiers.
- TypeScript handlers implement commands, order creation, form submission,
  feedback, permissions and other business operations.
- The core engine validates config and connects action identifiers to handlers.

This lets the owner change labels or menu layout without changing source code,
while preventing configuration data from running arbitrary code.

## 2. Example menu configuration

```json
{
  "key": "main",
  "version": 1,
  "title": "Welcome to the bot",
  "active": true,
  "layout": [
    [
      {
        "text": "Place order",
        "action": "orders.create"
      }
    ],
    [
      {
        "text": "Send feedback",
        "action": "feedback.create"
      },
      {
        "text": "About us",
        "action": "menu.about"
      }
    ]
  ]
}
```

This JSON is a configuration example, not executable code. Validate it with a
Zod schema before storing it and again when loading it. Each `action` must
exist in the TypeScript handler registry.

## 3. Example registry

```typescript
const actionHandlers = {
  "orders.create": createOrder,
  "feedback.create": createFeedback,
  "menu.about": showAbout,
};
```

Type the registry so invalid keys are caught during development. Do not call
`eval`, `Function`, dynamic imports derived from database values, or shell
commands from menu configuration.

## 4. Navigation rules

Each menu has a stable key. A button can:

- navigate to another menu key
- invoke a registered action
- return to a parent menu
- close or refresh the current menu

Persist current navigation state in `user_sessions` when a workflow spans
multiple updates. Do not rely on local process memory.

## 5. Callback design

Use short callback references, not the whole menu JSON. A callback can contain
a compact action code and a record ID. Store longer or sensitive context in
PostgreSQL and verify the caller's ownership before using it.

Keep callback values within Telegram's 1–64 byte limit. Validate both the
format and the business authorization at click time. A button being visible
is not proof that a user is authorized to perform its action.

## 6. Menu versions and cache behavior

Store `key`, `version`, `config`, `active`, `updated_at` and optionally
`published_at`. Keep one active published version per menu key. Validate before
publishing. If a config is invalid, continue serving the last known good
published version and report the configuration error to the admin.

A small in-memory cache is acceptable as a performance optimization, but the
PostgreSQL version remains authoritative. Cache misses and cold starts must
work correctly.

## 7. Recommended admin workflow

1. Admin opens Menu Management in Telegram.
2. Admin selects a menu.
3. Admin previews the current published menu.
4. Admin edits a draft through guided prompts or an imported JSON document.
5. Framework validates JSON and action keys.
6. Admin previews the draft.
7. Admin confirms publish.
8. Framework stores a new version and records an audit log.

For the first release, it is acceptable to edit JSON in Codespaces and publish
through a protected migration/seed command. A full Telegram JSON editor can be
added later; do not make it a Phase 1 dependency.


---

# 07 — Feature modules

## 1. Users and identity

Use Telegram user ID as the stable external identity key. Upsert the user when
an update arrives. Store only the fields the bot needs, such as display name,
username, language code and timestamps. Do not assume username is permanent or
unique.

## 2. Commands and message handlers

Commands are registered in TypeScript with command name, description,
permission requirements and handler. Example commands:

- `/start`: register/update user and show main menu
- `/help`: show available commands
- `/cancel`: cancel the user's active form or workflow
- `/admin`: open the owner/admin dashboard if authorized

Optional database metadata can control command visibility or descriptions,
but the executable handler remains in the code registry.

## 3. Forms

Form definitions are JSONB records with field key, label, type, required flag,
validation rules and display order. The TypeScript form engine validates each
answer and stores session state in `form_sessions`.

Suggested field types for the initial release:

- short text
- long text
- number
- email
- phone (store only when needed)
- single choice
- multiple choice
- confirmation

A form session must have an expiration time. `/cancel` should clear or mark a
session cancelled. Completed answers are stored in `form_submissions` with a
form version reference.

## 4. Orders

Minimum order lifecycle:

```text
DRAFT -> SUBMITTED -> CONFIRMED -> PROCESSING -> COMPLETED
                     |                 |
                     +----> CANCELLED <-+
```

Allowed transitions must be checked by the order service. Record every
important transition in `order_events`. Use an idempotency key when creating
an order so retrying the same request does not create a second order.

Keep payment processing out of the first release unless a concrete payment
provider and compliance requirements are selected.

## 5. Feedback

Store feedback category, message, optional rating, user reference, status and
created time. Provide a protected admin review command. Avoid publishing user
feedback publicly without consent and moderation.

## 6. Content submissions and moderation

Store content type, body or Telegram file identifiers, submitter, status,
moderator, review note and timestamps. Suggested moderation statuses:

`PENDING`, `APPROVED`, `REJECTED`, `NEEDS_CHANGES`, `ARCHIVED`.

Use Telegram `file_id` values when possible instead of downloading and storing
large files in the application database. Apply file-type and size policies
before accepting content.

## 7. Admin roles and permissions

Start with three roles:

- `OWNER`: full control; cannot be removed through ordinary admin commands.
- `ADMIN`: manage users, menus, forms, orders, content and broadcasts according
  to the configured permission set.
- `MODERATOR`: review feedback/content and perform explicitly granted actions.

Check permissions in TypeScript for every privileged action. A hidden button
is not an authorization control. Record sensitive changes in `audit_logs`.

## 8. Telegram-only admin dashboard

Routine administration is done inside a private Telegram chat with the bot.
The dashboard should offer menus for users, menus, forms, orders, feedback,
content, jobs, broadcasts and settings. Use pagination and confirmation prompts
for destructive actions. Require confirmation for bulk actions and deletion.


---

# 08 — Background jobs, scheduling and broadcasts

## 1. Why jobs are separate

Some actions should not run in the same interaction request: scheduled
publishing, large broadcasts, cleanup and retrying failed deliveries. Store
these operations in PostgreSQL so they survive function restarts and deploys.

## 2. Job lifecycle

Allowed statuses:

- `PENDING`
- `RUNNING`
- `COMPLETED`
- `FAILED`
- `CANCELLED`

Suggested retry policy:

```text
next_delay = min(base_delay * 2^attempts, max_delay)
next_run_at = now + next_delay + random_jitter
```

Set a maximum attempt count. After the limit, mark the job `FAILED` and expose
it in the admin dashboard for inspection or manual retry.

## 3. Safe job claiming

Use a short PostgreSQL transaction to claim a bounded number of due jobs.
PostgreSQL supports `FOR UPDATE SKIP LOCKED`, which is appropriate for
queue-like tables with multiple consumers.

Claim algorithm:

1. Begin transaction.
2. Select due `PENDING` jobs ordered by `next_run_at`.
3. Use `FOR UPDATE SKIP LOCKED` and a strict `LIMIT`.
4. Update selected records to `RUNNING`, set `locked_at`, `locked_by` and
   increment attempts.
5. Commit transaction.
6. Process jobs outside the claim transaction.
7. Record success or schedule retry in a new transaction.

Never keep a row lock open while calling Telegram.

## 4. Stale RUNNING recovery

A periodic recovery path should find jobs whose `locked_at` is older than the
configured lease duration. If the job has attempts remaining, return it to
`PENDING` with a backoff time. Otherwise mark it `FAILED`. Recovery must be
safe if executed more than once.

## 5. Cron dispatcher

Use one protected route:

`POST /internal/jobs/dispatch`

The route must verify the `Authorization: Bearer <CRON_SECRET>` header before
claiming jobs. Keep each invocation bounded by batch size and execution time.
Use a single Cron schedule to dispatch due jobs; the database determines which
jobs are actually ready.

Example `vercel.json` for a minute schedule:

```json
{
  "crons": [
    {
      "path": "/internal/jobs/dispatch",
      "schedule": "* * * * *"
    }
  ]
}
```

**Plan limitation:** Vercel Hobby Cron runs once per day with hour-level
precision. Vercel Pro supports once-per-minute schedules. Minute-level job
processing therefore requires Pro or a separate external scheduler. Validate
plan requirements before depending on a schedule.

## 6. Webhook work versus scheduled work

Interactive commands and callbacks should be handled during the webhook
request within its execution budget. Persist durable follow-up tasks before
returning success. Do not acknowledge a request and then rely on a detached
promise continuing after the response.

Cron is for due jobs, not for responding to interactive Telegram updates.

## 7. Broadcast design

A broadcast record stores message/template, status, schedule and creator.
Each recipient gets a `broadcast_recipients` row with outcome and attempt data.

Features:

- controlled batch size
- recipient-level success/failure tracking
- pause, resume and cancel
- skip blocked/deactivated recipients
- obey Telegram 429 `retry_after`
- prevent duplicate sends with delivery idempotency records
- record who created, paused, resumed or cancelled the campaign

Do not send an unlimited recipient list in one function invocation. Create
small batches and persist progress after each batch. Avoid blind retries after
ambiguous network timeouts; reconcile outcome where possible before resending.

## 8. Scale-up trigger

Move to a managed durable queue/workflow only when measured volume exceeds the
safe capacity of bounded database batches, or when separate fan-out consumers,
stronger workflow visibility or sustained high throughput are required.


---

# 09 — Security and privacy

## 1. Secrets

Keep these values out of source code and Git history:

- Telegram bot token
- Telegram webhook secret
- Neon database credentials
- Vercel Cron secret
- any future third-party API keys

Use `.env` only for local development, exclude it in `.gitignore`, and use
Vercel environment settings for deployed environments. If a secret is exposed,
rotate it immediately and review deployment logs and repository history.

## 2. Webhook authentication

Set Telegram's `secret_token` when registering the webhook. Telegram sends it
in `X-Telegram-Bot-Api-Secret-Token`. Compare it to
`TELEGRAM_WEBHOOK_SECRET` before parsing or processing the update. The secret
must use Telegram's permitted characters and length.

## 3. Authorization

- Store authorized Telegram IDs in `admin_users`.
- Check role/permission at the server for every admin action.
- Do not trust callback data, button visibility or message text as proof of
  authorization.
- Protect owner role changes and prevent removal of the last owner.
- Record sensitive actions in `audit_logs`.

## 4. Input validation and SQL

- Validate webhook bodies, JSON menu configuration and form definitions with
  Zod or equivalent schemas.
- Validate callback formats, action names, IDs and session ownership.
- Use parameterized SQL queries only.
- Enforce database foreign keys, unique constraints and check constraints.
- Limit text lengths and accepted file types/sizes.
- Never execute arbitrary code from a JSON configuration.

## 5. Rate limiting and abuse controls

- Apply request size limits and bounded processing.
- Add per-user limits for expensive operations and form submissions.
- Prefer persistent/shared rate-limit state where limits must be consistent
  across serverless instances. A process-local counter is only a best-effort
  optimization, not a reliable global limit.
- Respect Telegram `retry_after` responses.
- Add confirmation prompts for broadcasts and destructive admin actions.

## 6. Privacy and retention

Document what information the bot collects, why it is needed, how long it is
kept and how a user can request deletion. Collect the minimum data required.
Avoid logging message bodies, phone numbers, bot tokens or database URLs unless
there is a clear operational reason and access controls are in place.

Define retention windows for processed update payloads, form sessions,
submissions, audit logs and broadcast recipient outcomes. Use a deletion
workflow that removes or anonymizes data where legally and operationally
appropriate while preserving records that must be retained.

## 7. Database access

Use a least-privilege database role for the application where practical. Keep
migration credentials separate from runtime credentials. Restrict database
access through provider controls and TLS. Do not expose `DATABASE_URL` to any
browser-based public frontend.

## 8. Operational safeguards

- Back up production data and test restoration.
- Keep production and development databases separate.
- Use preview deployments with test credentials only.
- Require a deployment review before schema-destructive changes.
- Keep dependencies updated and review security advisories.


---

# 10 — Testing and acceptance checklist

## 1. Test layers

### Unit tests

Test pure logic without Telegram or PostgreSQL:

- callback parser and size validation
- menu JSON schema validation
- handler registry resolution
- role/permission decisions
- order status transitions
- retry delay calculation
- form field validation

### Integration tests

Use a dedicated test PostgreSQL database:

- migrations up/down
- user upsert
- update deduplication
- transaction rollback
- order + order event persistence
- form session expiry
- concurrent job claiming
- stale job recovery

### End-to-end tests

Use a Telegram test bot and non-production database:

- `/start` returns the main menu
- inline callback invokes the intended handler
- unknown callback fails safely
- admin-only action rejects ordinary users
- form answers persist across requests
- duplicate order/update does not create a duplicate record
- scheduled job dispatches a due task

## 2. Required failure tests

- invalid Telegram webhook secret
- malformed update JSON
- duplicate Telegram `update_id`
- Neon connection timeout or unavailability
- Telegram API timeout
- Telegram 429 response with `retry_after`
- unknown handler key in a menu config
- expired form session
- unauthorized admin callback
- duplicate order submission
- function termination while a job is RUNNING
- interrupted broadcast batch
- migration failure and rollback procedure

## 3. Acceptance checklist

### Core

- [ ] Health route responds without exposing secrets.
- [ ] Webhook accepts only authenticated Telegram requests.
- [ ] Update IDs are deduplicated by database constraint.
- [ ] Commands and callbacks route to registered TypeScript handlers.
- [ ] Unknown commands/actions produce safe responses.

### Menus

- [ ] Menus load from PostgreSQL JSONB.
- [ ] Invalid menu configuration cannot be published.
- [ ] Nested navigation and back navigation work.
- [ ] Callback values stay within Telegram's size limit.
- [ ] Unauthorized users cannot invoke privileged callbacks.

### Features

- [ ] Forms persist sessions and submissions.
- [ ] Expired sessions are rejected or restarted.
- [ ] Orders are created idempotently.
- [ ] Order transitions are recorded.
- [ ] Feedback/content can be reviewed by permitted admins.

### Jobs

- [ ] Jobs are claimed in bounded batches.
- [ ] Multiple dispatch invocations do not claim the same active job.
- [ ] Retry limits and backoff work.
- [ ] Stale RUNNING jobs are recovered.
- [ ] Broadcast recipients have individual outcomes.
- [ ] Pause, resume and cancel are enforced.

### Production

- [ ] Production secrets are configured in Vercel.
- [ ] Production database migrations are applied.
- [ ] Telegram webhook points to production URL.
- [ ] `getWebhookInfo` shows the expected endpoint and no persistent errors.
- [ ] Backup and restore procedures have been tested.
- [ ] Rollback steps are documented.


---

# 11 — Deployment runbook

## 1. Prepare Neon PostgreSQL

1. Sign in to Neon and create a project.
2. Select a region reasonably close to the Vercel deployment region.
3. Create the application database/role as needed.
4. Copy the **pooled** connection string for runtime traffic.
5. Copy the **direct** connection string for migrations.
6. Add both strings to local Codespaces secrets and Vercel environment settings.
7. Run migrations against the development database first.

Keep `DATABASE_URL` pooled (hostname includes `-pooler`) and
`MIGRATION_DATABASE_URL` direct.

## 2. Prepare Telegram bot

1. Open `@BotFather` in Telegram.
2. Send `/newbot` and follow the prompts.
3. Save the bot token in a password manager or secure secret store.
4. Do not put the token in source code or a public message.
5. Record the bot username for the README, not the token.

## 3. Deploy to Vercel

1. Sign in to Vercel.
2. Import the private GitHub repository.
3. Confirm the project uses Node 26.x.
4. Set the build command to the project's TypeScript build command if required
   by the deployment configuration.
5. Add environment variables for the Production environment.
6. Add separate Development/Preview values where used.
7. Deploy and record the production URL.

Vercel's Fastify integration detects a Fastify entrypoint such as
`src/index.ts` and deploys the application as a Function. Follow its current
Fastify guide if the deployment detector reports an entrypoint error.

## 4. Required production environment variables

```text
NODE_ENV=production
LOG_LEVEL=info
TELEGRAM_BOT_TOKEN=...
TELEGRAM_WEBHOOK_SECRET=...
TELEGRAM_WEBHOOK_URL=https://YOUR-PROJECT.vercel.app/telegram/webhook
DATABASE_URL=...pooled-neon-url...
MIGRATION_DATABASE_URL=...direct-neon-url...
ADMIN_TELEGRAM_IDS=123456789
CRON_SECRET=...
FORM_SESSION_TTL_HOURS=24
JOB_BATCH_SIZE=10
BROADCAST_BATCH_SIZE=20
BROADCAST_RATE_PER_SEC=20
BOT_TIMEZONE=Asia/Manila
```

Never put actual secrets in this document or repository. Use the Vercel project
settings to configure them.

## 5. Apply migrations

Apply migrations as a controlled step using the direct connection string.
Verify the migration version table and run a basic database query after deploy.
Do not assume a successful application build means the database schema is up
 to date.

## 6. Register the webhook

Call Telegram's `setWebhook` method with:

- `url`: the production webhook URL
- `secret_token`: the configured webhook secret
- `allowed_updates`: at least `message`, `callback_query`, and `my_chat_member`
- `drop_pending_updates`: normally `false` unless intentionally discarding old
  pending updates
- `max_connections`: choose a conservative value for the expected workload

Use a secure local terminal or deployment secret process. Do not place the bot
token in a public README, shell history, screenshot or chat message.

Example request shape (replace placeholders securely):

```text
POST https://api.telegram.org/bot<TOKEN>/setWebhook
Content-Type: application/json

{
  "url": "https://YOUR-PROJECT.vercel.app/telegram/webhook",
  "secret_token": "YOUR_WEBHOOK_SECRET",
  "allowed_updates": [
    "message",
    "callback_query",
    "my_chat_member"
  ],
  "drop_pending_updates": false
}
```

## 7. Verify deployment

- Open `https://YOUR-PROJECT.vercel.app/health`.
- Call Telegram `getMe` using a secure terminal to verify token validity.
- Call Telegram `getWebhookInfo` and check URL, pending count and last error.
- Send `/start` to the bot.
- Press each initial keyboard button.
- Verify user/update rows in Neon.
- Test an unauthorized admin command.
- Test one job using the protected dispatch route in a non-production test.

## 8. Rollback

1. Use Vercel's previous known-good deployment rollback.
2. Confirm the webhook URL remains valid; it normally continues to target the
   production domain.
3. If a migration introduced an incompatible schema change, use the documented
   forward-fix or migration rollback procedure. Do not assume application
   rollback automatically reverses database changes.
4. Check logs, database health and `getWebhookInfo`.
5. Record the incident and the corrective action.


---

# 12 — Operations and maintenance

## 1. Daily/weekly checks

For a small framework, keep operations simple:

- Review Vercel runtime errors and request failures.
- Check Telegram `getWebhookInfo` for pending updates and recent webhook errors.
- Review failed jobs and stale `RUNNING` jobs.
- Check Neon database health, compute usage and connection counts.
- Review broadcasts with high failure rates.
- Check provider usage and billing alerts.

## 2. Logging rules

Use structured JSON logs with:

- timestamp
- severity
- request/correlation ID
- Telegram update ID where applicable
- route or module
- event name
- duration
- sanitized error code/message

Do not log bot tokens, webhook secrets, database URLs, full personal messages
or unnecessary user profile data.

## 3. Database backups

Configure backups/restore points according to the selected Neon plan and
retention requirements. In addition:

- export important data periodically if the business requires independent
  retention
- test restore into a non-production database
- document recovery point and recovery time expectations
- keep the migration history in GitHub

A backup policy is incomplete until a restore test succeeds.

## 4. Incident playbooks

### Telegram webhook failing

1. Check Vercel deployment status and runtime logs.
2. Check `getWebhookInfo` for last error and pending updates.
3. Verify production webhook URL and secret environment variable.
4. Check Neon connectivity and recent migrations.
5. Deploy a fix or roll back to a known-good deployment.

### Database unavailable

1. Stop optional/background job dispatch.
2. Check Neon status and connection limits.
3. Confirm the app uses the pooled URL for runtime.
4. Avoid retry storms; use bounded backoff.
5. After recovery, process retained updates/jobs safely.

### Broadcast interrupted

1. Pause the campaign.
2. Inspect recipient outcomes.
3. Identify uncertain/in-flight sends.
4. Reconcile before retrying uncertain deliveries.
5. Resume in small batches and watch Telegram 429 responses.

### Secret exposure

1. Rotate the exposed token/secret at its issuer.
2. Update Codespaces and Vercel secrets.
3. Redeploy if needed.
4. Review logs and Git history.
5. Remove exposed copies and document the incident.

## 5. Change management

Before a production change:

1. Commit the change to GitHub.
2. Run lint/build/tests.
3. Verify migrations on development database.
4. Inspect a Vercel Preview deployment where applicable.
5. Deploy to production.
6. Run a smoke test.
7. Keep the prior deployment available for rollback.

## 6. Ownership from Android

The owner uses:

- Telegram: routine bot administration
- GitHub: source code and version history
- Codespaces: development and tests
- Vercel: deployments, runtime logs and environment settings
- Neon: database health, SQL console, backup/restore controls

A personal Android process is never part of production runtime.


---

# 13 — Implementation roadmap

This roadmap is designed for a beginner working through Android Chrome and
Codespaces. Complete the phase's exit criteria before moving on.

## Phase 1 — Development workspace

**Build:** private GitHub repository and Codespace.  
**Learn:** repository, terminal, Node.js and npm.  
**Exit criteria:** Node 26.x, npm and Git work; first README commit is pushed.

## Phase 2 — TypeScript and Fastify foundation

**Build:** `src/index.ts`, `src/app.ts`, `/health`, environment validation,
logger and error handler.  
**Learn:** TypeScript files, npm scripts, Fastify routes and environment
variables.  
**Exit criteria:** local development server starts and `/health` returns a
safe response; `npm run build` passes.

## Phase 3 — PostgreSQL foundation

**Build:** Neon development database, `pg` pool, migration tool, first user,
settings and processed-update migrations.  
**Learn:** tables, primary keys, unique constraints, queries and transactions.
  
**Exit criteria:** app connects using pooled URL, migrations use direct URL,
and a test row can be inserted/read.

## Phase 4 — Telegram webhook and core router

**Build:** Telegram client, secret validation, Zod update validation,
deduplication and `/start`.  
**Learn:** HTTP POST, webhook headers, JSON and idempotency.  
**Exit criteria:** test bot sends `/start`, receives response, and duplicate
update ID does not repeat the same action.

## Phase 5 — Hybrid menu engine

**Build:** JSONB menus, Zod schema, keyboard renderer, callback parser,
navigation state and handler registry.  
**Learn:** JSON configuration, callback data and registry mapping.  
**Exit criteria:** nested menus work; unknown action is rejected safely; menu
labels can be changed in data without modifying handler code.

## Phase 6 — Business modules

**Build:** forms, form sessions, submissions, orders, order events, feedback
and content submissions.  
**Learn:** state machines, validation and database transactions.  
**Exit criteria:** sample form and order journeys persist data and prevent
accidental duplicate creation.

## Phase 7 — Admin dashboard and permissions

**Build:** owner/admin/moderator roles, permission checks, admin Telegram menu
and audit logs.  
**Learn:** authorization and protected operations.  
**Exit criteria:** normal users cannot invoke admin actions; admin actions are
audited; destructive actions require confirmation.

## Phase 8 — Jobs and broadcasts

**Build:** jobs table, bounded dispatcher, retries, stale-job recovery,
broadcast campaigns and recipient outcomes.  
**Learn:** cron, job claims, retry/backoff and rate limits.  
**Exit criteria:** due job executes; concurrent dispatchers do not claim the
same job; failure retries; broadcast can pause/resume/cancel.

## Phase 9 — Testing and hardening

**Build:** unit/integration/end-to-end tests, backup checks, privacy deletion
procedure, log policy and incident notes.  
**Exit criteria:** `docs/10-testing-acceptance.md` is completed and restore is
tested.

## Phase 10 — Production deployment

**Build:** Vercel production environment, Neon production database, Telegram
webhook and Cron configuration.  
**Exit criteria:** full smoke test passes, webhook status is healthy, production
secrets are configured, rollback procedure is known.

## Recommended order of code delivery

Do not build orders, admin dashboard or broadcast before the webhook and
update router work. Do not build a visual JSON editor before the JSON schema
and handler registry are stable. Build the smallest end-to-end path first:

`/start` -> database user -> JSON menu -> callback -> registered handler ->
Telegram reply.


---

# 14 — Decisions, limits and glossary

## 1. Architecture decisions

### ADR-001: Modular monolith

**Decision:** one Fastify application with feature modules.  
**Reason:** simplest deployment and maintenance model for one developer.  
**Revisit when:** features need independent deployment or measured scaling
requires separate services.

### ADR-002: Hybrid menu configuration

**Decision:** JSONB stores menu presentation/navigation; TypeScript contains
registered handlers and business logic.  
**Reason:** editable menus without executing arbitrary code from data.  
**Rule:** menu configs can name a registered action, never provide source code.

### ADR-003: Serverless webhook hosting

**Decision:** Telegram webhooks into Fastify on Vercel.  
**Reason:** no always-on personal device or long-running bot process.  
**Rule:** all durable state goes to PostgreSQL; no detached work is assumed to
survive a response.

### ADR-004: Neon pooled runtime connection

**Decision:** use pooled Neon connection for runtime and direct connection for
migrations.  
**Reason:** serverless invocations can create many short-lived connections.

### ADR-005: PostgreSQL jobs for first release

**Decision:** use a bounded PostgreSQL job queue before adding a separate
broker.  
**Reason:** fewer services and lower setup complexity.  
**Revisit when:** measured broadcast volume or job workflow needs justify a
managed durable queue/workflow service.

## 2. Current runtime baseline

Use Node.js 26.x LTS. The Node.js release schedule lists Node 20 as end-of-life
on 24 March 2026 and Node 26 as LTS as of October 2026. Vercel announced Node
26 LTS generally available for builds and Functions on 29 October 2026.

References:

- https://nodejs.org/en/about/previous-releases
- https://vercel.com/changelog/node-js-26-lts-is-now-generally-available-on-vercel
- https://vercel.com/docs/functions/runtimes/node-js/node-js-versions

## 3. Current Vercel scheduling limitation

Vercel's July 2026 event-driven architecture guide states that Hobby Cron runs
once per day with hour-level precision (±59 minutes), while Pro and Enterprise
support once-per-minute scheduling. Verify plan limits and prices before
production. Hobby is intended for personal, non-commercial use under Vercel's
plan terms; commercial deployment may require Pro.

References:

- https://vercel.com/i/event-driven-architecture
- https://vercel.com/docs/plans/hobby
- https://vercel.com/docs/limits

## 4. Current platform references

- Fastify on Vercel: https://vercel.com/docs/frameworks/backend/fastify
- Vercel Node.js runtime: https://vercel.com/docs/functions/runtimes/node-js
- Vercel Cron config: https://vercel.com/docs/project-configuration/vercel-json
- Telegram Bot API: https://core.telegram.org/bots/api
- Neon connection pooling: https://neon.com/docs/connect/connection-pooling
- PostgreSQL `SKIP LOCKED`: https://www.postgresql.org/docs/current/sql-select.html

## 5. Glossary

| Term | Meaning |
|---|---|
| Webhook | HTTPS request Telegram sends to the bot backend for an update |
| Update | Telegram event such as a message or callback query |
| Callback query | Event created when a user presses an inline keyboard button |
| Idempotency | Repeating the same operation does not repeat its side effect |
| JSONB | PostgreSQL type for storing and querying JSON data |
| Handler registry | Fixed map of action keys to TypeScript functions |
| Modular monolith | One deployable application divided into internal modules |
| Serverless function | Short-lived cloud execution triggered by a request or schedule |
| Cron | Time-based schedule that invokes an endpoint |
| Job lease | Temporary claim showing which worker is processing a job |
| `SKIP LOCKED` | PostgreSQL option to skip rows already locked by another worker |
| Pooled connection | Shared/reused database connection via a pooler |
| Migration | Version-controlled database schema change |
| RBAC | Role-based access control |

## 6. Explicit non-goals for version 1

- Kubernetes or container orchestration
- Microservices
- Redis or Kafka
- A permanent background worker process
- A separate web administration panel
- Enterprise analytics or a multi-region active-active database
- General-purpose plugin execution from database configuration

These can be considered later only when a concrete requirement justifies them.
