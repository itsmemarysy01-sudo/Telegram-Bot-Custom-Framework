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
