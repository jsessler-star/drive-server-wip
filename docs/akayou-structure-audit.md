# AKAYOU Structure Audit Baseline

Repository: `jsessler-star/drive-server-wip`
Branch: `akayou/repo-structure-audit`
Base branch: `master`
Context: Internxt Drive Server WIP / NestJS API / Clean Architecture / DDD

## Purpose

This document is the initial AKAYOU-safe repository map. It records observed structure and safe next steps without changing application code.

## Confirmed project identity

- Project name: `drive-server-wip`
- Author: Internxt
- Runtime target: Node 20 Iron according to README badge
- Application type: NestJS API for Drive
- Architectural claim: Clean Architecture and DDD
- Default runtime global prefix: `/api`

## Installation and runtime anchors

README flow:

1. Copy `.npmrc.template` to `.npmrc`.
2. Fill environment file from `.env.template`.
3. Install dependencies with `npm ci`.
4. Start production mode with `npm run start`.
5. Start development mode with `npm run start:dev`.
6. README mentions Docker via `docker-compose up`, but `docker-compose.yml` was not found during this first connector check.

## Main entry points

- `src/main.ts`
  - Loads `.env.${NODE_ENV}` via dotenv.
  - Creates Nest Express app from `AppModule`.
  - Enables CORS with Internxt-specific headers.
  - Enables validation pipe and response/request interceptors.
  - Enables Helmet.
  - Sets global prefix to `api`.
  - Enables Swagger in non-production environments.

- `src/app.module.ts`
  - Central composition root.
  - Configures pino logger.
  - Loads configuration globally.
  - Configures Sequelize with PostgreSQL dialect.
  - Enables EventEmitter.
  - Conditionally loads `JobsModule` when `EXECUTE_JOBS=true`.
  - Registers global HTTP exception filter and global auth guard.

## Main modules observed from AppModule

Core/user-facing modules:

- `FileModule`
- `FolderModule`
- `TrashModule`
- `AuthModule`
- `UserModule`
- `ShareModule`
- `SendModule`
- `DeviceModule`
- `ThumbnailModule`
- `FuzzySearchModule`
- `SharingModule`
- `AppSumoModule`
- `PlanModule`
- `WorkspacesModule`
- `GatewayModule`
- `ReferralModule`

Infrastructure/external/shared modules:

- `NotificationModule`
- `NotificationsModule`
- `BridgeModule`
- `CryptoModule`
- `SharedWorkspaceModule`
- `JobsModule`
- `CacheManagerModule`
- `HealthModule`

## Data and infrastructure dependencies

Observed dependency categories:

- NestJS 11 framework packages
- Sequelize / sequelize-typescript
- PostgreSQL driver `pg`
- Redis / ioredis / BullMQ
- AWS S3 SDK and multer-s3
- Internxt packages: `@internxt/inxt-js`, `@internxt/lib`
- OpenPGP and crypto libraries
- SendGrid, Stripe, New Relic, Sentry-style configuration
- Swagger / OpenAPI support

## Security hygiene observations

- `.env.template` contains many secret-like placeholder values, including crypto/JWT/gateway/mail/payment/service tokens and a private-key-shaped block.
- Treat all template values as non-production placeholders unless independently verified.
- Recommended next action: create a sanitized `.env.example` or clean the existing template after confirming expected local-development behavior.
- Do not commit real credentials.

## First dependency graph notes

- `FileModule` depends on file/folder/thumbnail/sharing/workspaces/user/notification/usage/feature-limit/trash/cache-manager concerns.
- `FolderModule` depends on file/user/crypto/sharing/workspaces/notification/trash/feature-limit/cache-manager concerns.
- `AuthModule` depends on user, keyserver, workspace, cache-manager, feature-limit, audit logs, JWT, Passport, captcha and crypto concerns.

## Risk/attention points for next pass

1. Environment template hygiene and secret-like values.
2. README mentions Docker Compose, but initial check did not find `docker-compose.yml`.
3. Need full route/controller inventory.
4. Need database model and migration inventory.
5. Need job/cron inventory, especially `EXECUTE_JOBS=true` path.
6. Need external service map: storage, notifications, payments, SendGrid/Klaviyo, APN, New Relic/Sentry, gateway.
7. Need local-run verification plan before any runtime execution.

## Safe next steps

1. Build controller/route inventory.
2. Build Sequelize model/migration inventory.
3. Build env-var inventory and classify by local/dev/prod/secrets.
4. Compare README run instructions against actual repository files.
5. Only after inventory: propose minimal setup patch or documentation correction.
