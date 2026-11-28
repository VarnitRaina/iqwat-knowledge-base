# iqwat — Project Knowledge Base

> **iqwat** is a Kashmiri Pandit (KP) community platform built by **Kay**, **Kanjam**, **Siddharth**, **Rishi**, and **Varnit**. This knowledge base tracks every architectural decision, system design, service contract, PR/commit milestone, chat decision, issue/fix, and beginner-friendly explanation across the entire project.

*Last updated: November 28, 2026*

---

## Documentation Index

| Document | What It Covers |
|---|---|
| [README.md](README.md) | Master overview: team, architecture evolution, all services, CI/CD & Railway, PR history, chat decisions, issues log, next steps |
| [docs/notification-service-deep-dive.md](docs/notification-service-deep-dive.md) | Complete guide to `notificationService` (v1 AWS/DynamoDB history → v2 PostgreSQL/Gradle/H2/Docker → Kay's `202 Accepted` async job + queue design) |
| [docs/marketplace-system-design.md](docs/marketplace-system-design.md) | Kashmiri Marketplace (MVP): HLD evolution, all 12 database tables (`marketplace` schema), and complete REST API contract |
| [docs/matrimonial-and-festival-design.md](docs/matrimonial-and-festival-design.md) | Matrimonial + Wedding Marketplace design, pricing model, and Festival/Calendar service (`festivalService` + `admin-ui`) |

---

## Repositories & Links

- **Main Codebase (Team Repo):** `https://github.com/kanjambhatlidhoo/iqwat`
- **Knowledge Base Repo:** `https://github.com/VarnitRaina/iqwat-knowledge-base`
- **Codebase Backup Snapshot:** `https://github.com/VarnitRaina/iqwat-codebase`
- **Confluence System Design Space:** `https://yiqwat.atlassian.net/wiki/spaces/SD/folder/65671`
  - First doc created (Nov 21, 2026): *Festival Service System Design* (`https://yiqwat.atlassian.net/wiki/spaces/SD/pages/196757/Festival+Service+System+Design`)
- **AI Dev Plugins Shared by Kay (Nov 22, 2026):**
  - `graphify` (`https://github.com/Graphify-Labs/graphify`) — builds a queryable knowledge graph of the repo/schemas/docs to save tokens
  - `ponytail` (`https://github.com/dietrichgebert/ponytail`) — keeps feature code minimal and tech debt low

---

## 1. Team & Roles

| Member | Primary Focus |
|---|---|
| **Kay** | Project lead, architecture & system design, `festivalService` / calendar sync, Confluence docs |
| **Kanjam** | Lead backend & infra (`userService`, central Railway IaC, GitHub Actions CI/CD, `development`/`preprod` pipeline, code reviews) |
| **Siddharth** | Backend dev, reviews, Matrimonial / product design discussions |
| **Rishi Bhat** | Backend dev (`vendorService` — PR on branch `66-vendor-service`) |
| **Varnit Raina** | Backend dev (`notificationService` — REST APIs, PostgreSQL/Flyway migration, H2/Mockito tests, Railway/Docker config, upcoming async job queue) |

---

## 2. Project Evolution Timeline

### Phase 1 — Initial Setup & AWS Exploration (Sept 2026)
- `userService` initialized on Spring Boot + Gradle + PostgreSQL + Flyway + Google OAuth2.
- `notificationService` v1 initialized by Varnit on Maven + Spring Boot 4.1.1 + AWS (DynamoDB, SNS, 3 SQS queues + DLQs, Terraform with 26 AWS resources, planned Python Lambda workers + SES) on branch `feature/14-dynamodb-integration` (PR #18).

### Phase 2 — Infra Pivot to Railway + PostgreSQL (Oct 2026)
- Team standardized hosting on **Railway** via IaC (`.railway/railway.ts`) and GitHub Actions (`feature/22-central-infra-service`, PRs #23–#31).
- `notificationService` was migrated off Maven + DynamoDB onto **Gradle + PostgreSQL + Flyway + multi-stage Docker** to match `userService` (`feature/notification-service-postgres`, PR #44 merged Oct 12, 2026).
- `userService` added Argon2 password hashing, login/logout, refresh tokens, and **JWT Bearer authentication** (`feature/32-fixes-in-user-service`, PR #55).
- `festivalService` + `admin-ui` (React calendar dashboard) were built and added to Railway (`feature/48-calendar-service-creation`, PRs #56, #59, #62).

### Phase 3 — CI/CD Runners, `preprod` & Kashmiri Marketplace (Nov 2026)
- Kanjam added automated GitHub Actions CI runners (`pr-ci.yaml`, `_service-ci.yaml`, `deploy-preprod.yaml`, `sync-development.yaml`, PRs #63–#68, #92) and a `development` branch for testing on `preprod`.
- Team defined the 3 core product pillars:
  1. **Kashmiri Marketplace (MVP)** — immediate priority (`vendorService`, `inventoryService`, `cartService`, `orderService` + `payment_ledger` + `notificationService`)
  2. **Matrimonial + Wedding Marketplace** — Hinge / Shaadi.com / Jeevansathi-inspired matching + Tekni matching + vendor marketplace (caterer, guru, venue)
  3. **Calendar / Festival & Community Events** — `festivalService` + `admin-ui` + blogs
- Rishi built `vendorService` on `66-vendor-service` (which already calls `notificationService`'s `POST /notifications` via `NotificationClient`).
- Varnit fixed `notificationService` CI tests (Mockito unit tests + H2 PostgreSQL-mode test config), made its `Dockerfile` dual-context, and registered `notification_db` + `notification-service` in `.railway/railway.ts` & `deploy-preprod.yaml` (branch `fix/notification-service-ci-railway`).
- Kay clarified the async job architecture for `notificationService`: `POST /notifications` should immediately enqueue a job onto an internal queue and return `jobId` + success (`202 Accepted`), while a background worker processes DB writes and delivery channels asynchronously.

---

## 3. Monorepo & Services Architecture

```text
iqwat/
├── .github/workflows/
│   ├── pr-ci.yaml             ← Path-filtered CI on PRs to main / development
│   ├── _service-ci.yaml       ← Runs ./gradlew :services:<service>:build
│   ├── build-infra-ci.yaml    ← Runs railway plan on PR, railway apply on merge
│   ├── deploy-preprod.yaml    ← Manual workflow_dispatch deploy to Railway preprod
│   └── sync-development.yaml  ← Weekly Sunday merge main → development
├── .railway/
│   └── railway.ts             ← Railway IaC (Postgres DBs + services)
├── settings.gradle            ← Root Gradle monorepo (userService, notificationService)
└── services/
    ├── userService/           ← Auth, signup, login/logout, Google OAuth, JWTs, user_db
    ├── notificationService/   ← Notifications API, Flyway, H2 tests, (next: async job queue + JWT)
    ├── festivalService/       ← Festivals, user preferences, .ics calendar feed, calendar_db
    ├── admin-ui/              ← React UI (calendar-events) talking to festival-service internal URL
    ├── vendorService/         ← (PR branch 66-vendor-service) Vendor onboarding, KYC, cities, reviews
    └── misc_docs/             ← Early infra diagram (infra.MD)
```

### Services Summary

| Service | Package / Tech | Database | Key Endpoints | Status |
|---|---|---|---|---|
| **userService** | `com.user.userService`, Spring Boot 4.1.1, Gradle, Argon2, JWT, OAuth2 | PostgreSQL (`user_db`, schema `users`) | `/api/users/signup`, `/login`, `/refresh`, `/logout`, `/oauth2/google`, `/login/oauth2/code/google`, `/{userId}`, `/delete/{userId}`, `/health` | Deployed on Railway (`main`) |
| **notificationService** | `com.iqwat.notification`, Spring Boot 4.1.1, Gradle, JPA, Flyway | PostgreSQL (`notification_db`) | `POST /notifications`, `GET /notifications`, `GET /notifications/unread-count`, `PATCH /notifications/{id}/mark-read`, `/health`, `/actuator/health` | PR open (`fix/notification-service-ci-railway`) for CI + Railway `preprod` |
| **festivalService** | `com.festival.festivalservice`, Spring Boot 4.1.1, Gradle, Flyway | PostgreSQL (`calendar_db`) | `/api/festival/*`, `/api/user-festival/*`, `/api/calendar/*` (`.ics` feed) | Deployed on Railway (`main`) |
| **admin-ui** | React 19 (`services/admin-ui/calendar-events`), Node 22 | None (calls `festival-service.railway.internal:8080`) | Web UI | Deployed on Railway (`main`) |
| **vendorService** | `com.vendor.vendorService`, Spring Boot, Gradle, JWT, Flyway | PostgreSQL (schema `vendors`) | `/api/marketplace/vendors*`, `/kyc`, `/cities`, `/reviews`, `/orders/{orderId}/review` | Open on branch `66-vendor-service` |

---

## 4. CI/CD & Railway Deployment Flow

### Branching & Environments
- **`main`** → Production source of truth. Merging `.railway/**` changes runs `Railway Config / apply`.
- **`development`** → Preprod integration branch. Developers merge feature branches into `development` (or run **Actions → "Deploy to preprod"** on a branch) to test live on Railway `preprod`.
- **Weekly sync** → `sync-development.yaml` merges `origin/main` into `development` every Sunday at 02:00 UTC.

### How GitHub Actions Works on Every PR
1. **`PR Checks / changes`** (`dorny/paths-filter@v3`): detects which service directory changed so unchanged services are skipped.
2. **`PR Checks / backend (<service>) / build`**: runs `./gradlew :services:<service>:build` (compiles + runs JUnit tests).
3. **`PR Checks / docker (<service>)`**: builds `services/<service>/Dockerfile` (uses repo root `.` for `notificationService` in `pr-ci.yaml`, service directory for others; `notificationService`'s Dockerfile now supports both!).
4. **`PR Checks / secret-scan`**: runs `gitleaks` to catch accidentally committed secrets.
5. **`PR Checks / dependency-review`**: runs `actions/dependency-review-action@v4` (note: fails on private repos unless GitHub Advanced Security + Dependency Graph is enabled).
6. **`Railway Config / plan`** (when `.railway/**` changes): previews infrastructure diffs against `preprod`. **`apply`** runs automatically after the PR is merged.

---

## 5. Team Chat History & Decisions Log (Oct – Nov 2026)

| Date | Who | Summary of Discussion / Decision |
|---|---|---|
| **Oct 20, 2026** | Kay | Halfway through Calendar service; working on cron job and Google auth token. Asked team for progress updates and next features. |
| **Nov 9–16, 2026** | Kay, Siddharth, Varnit | Discussed Matrimonial architecture: Kay shared Hinge staff-level system design; Siddharth suggested Shaadi.com / Jeevansathi as better reference; Varnit agreed. |
| **Nov 16, 2026** | Kanjam | Added GitHub CI runners and `development` branch; instructed team to merge into `development` and run the preprod deploy action to test on `preprod`. Joked about Rishi's large `feat(vendorService)` PR. |
| **Nov 21, 2026** | Kay | Set up Confluence (`yiqwat.atlassian.net/wiki/spaces/SD/...`) and published the first system design doc (*Festival Service System Design*). |
| **Nov 21, 2026** | Kanjam | Directed team to start on **Vendor Service, Inventory Service, and Cart Service**—starting with deeper system design, DB structure, APIs, and noting **message queues** will be required. |
| **Nov 21, 2026** | Kay | Asked Varnit whether `notificationService` handles intra-service communication + user notifications, making it a central service. |
| **Nov 22, 2026** | Kay | Shared `graphify` and `ponytail` plugins for lower-token repo search and minimal-debt feature development. |
| **Nov 28, 2026** | Kay & Varnit | Clarified `notificationService` design: don't process notifications synchronously on an HTTP call—either consume from a queue or have `POST /notifications` immediately create a job on an internal queue and return `jobId` + success right away to the caller while the worker processes asynchronously. |

---

## 6. Pull Request & Commit Milestones

| PR / Branch | Key Change |
|---|---|
| **PR #8, #10, #19, #20, #21** | `userService` initialization, Google OAuth2, user update/get, Docker config, `misc_docs/infra.MD` |
| **PR #12, #18** (`feature/14-dynamodb-integration`) | `notificationService` v1 (Maven + DynamoDB + SNS + SQS + Terraform) |
| **PR #23–#28** (`feature/22-central-infra-service`) | Central Railway IaC (`.railway/railway.ts`) and infra CI workflow |
| **PR #29–#31** (`fix/getting-user-service-up-on-railway`) | Fixed Flyway/DB config and permitted healthcheck for `userService` on Railway |
| **PR #36–#45, #55** (`feature/32-fixes-in-user-service`) | Argon2 password hashing, login/logout, refresh tokens, JWT Bearer auth (`JwtService`, `JwtAuthFilter`) |
| **PR #44** (`feature/notification-service-postgres`) | Migrated `notificationService` to PostgreSQL, Flyway, Gradle, multi-stage Dockerfile; extracted `NotificationType` enum & moved builder to service |
| **PR #56, #59, #62** (`feature/48-calendar-service-creation`) | `festivalService`, `admin-ui` calendar dashboard, and Railway config for both |
| **PR #63–#68, #92** (`60-create-ci-runners`) | Added `pr-ci.yaml`, `_service-ci.yaml`, `deploy-preprod.yaml`, `sync-development.yaml`; removed `dependabot.yml` |
| **Branch `66-vendor-service`** | `vendorService` implementation (onboarding, KYC, serviceable cities, reviews, `NotificationClient`, `OrderServiceClient`, `VendorServiceTest`) |
| **Branch `fix/notification-service-ci-railway`** *(Open PR)* | Added `NotificationServiceTest`, H2 PostgreSQL-mode test config, standard `TIMESTAMP WITH TIME ZONE` in Flyway V1, dual-context `Dockerfile` + `settings.gradle` + `.dockerignore`, and added `notification_db` + `notification-service` to `.railway/railway.ts` & `deploy-preprod.yaml` |

---

## 7. Issues & Fixes Log

| Issue | Root Cause | Fix |
|---|---|---|
| Spring Boot `4.0.8.RELEASE` / `spring-boot-starter-webmvc` errors (Sept) | Artifact/version differences in Spring Boot 4.x | Used Spring Boot `4.1.1` and `spring-boot-starter-web` |
| `boolean read` JSON parse error (Sept) | Primitive `boolean` cannot represent `null` | Used wrapper `Boolean read` (Lombok generates `getRead()`) |
| Local `main` showed old Maven/DynamoDB code (`pom.xml`) instead of `upstream/main` | Local `main` pointed to backup `iqwat-codebase` snapshot (`2ad9833`) instead of `kanjambhatlidhoo/iqwat` (`9ac2ca1`) | Created branch directly from `upstream/main`: `git checkout -B fix/notification-service-ci-railway upstream/main` |
| `NotificationServiceApplicationTests` failed on Gradle test (`FlywaySqlUnableToConnectToDbException`) | `@SpringBootTest` tried connecting to `localhost:5432` Postgres (not present in CI) | Added `testRuntimeOnly 'com.h2database:h2'` + `src/test/resources/application.yaml` (`jdbc:h2:mem:notification_test;MODE=PostgreSQL;DB_CLOSE_DELAY=-1`) |
| Flyway failed in H2: `Unknown data type: "TIMESTAMPTZ"` | `TIMESTAMPTZ` is a Postgres alias not recognized by H2 parser | Changed `V1__create_notifications_table.sql` to standard SQL `TIMESTAMP WITH TIME ZONE` (identical in Postgres, works in H2) |
| `notificationService` Dockerfile failed when built from `services/notificationService` | Original `Dockerfile` copied `settings.gradle` / `gradlew` from repo root only | Added local `settings.gradle` + `.dockerignore` and updated `Dockerfile` to detect repo root vs service directory |
| `PR Checks / dependency-review` failed in 7s on private repo | GitHub Advanced Security + Dependency Graph not enabled in repo settings | Non-code repo/workflow setting for Kanjam (either enable GHAS or remove `dependency-review` from `pr-ci.yaml`) |

---

## 8. Beginner Core Concepts & Glossary

| Term | Meaning |
|---|---|
| **Monorepo** | One Git repo (`iqwat`) holding multiple independent services (`services/*`). |
| **Microservice** | An independent server with its own database and responsibilities (e.g., `userService`, `notificationService`). |
| **Intra-service communication** | One backend service talking to another (via REST HTTP `RestClient` or via a Message Queue). |
| **Async Job / `202 Accepted`** | Caller sends `POST`, server immediately queues a job and returns `202` + `jobId` instead of making the caller wait while DB/email/push finishes. |
| **Message Queue** | A buffer/mailbox (e.g., PostgreSQL job table/outbox, RabbitMQ, Redis, or AWS SQS) that holds tasks safely and retries on failure. |
| **DTO** | Data Transfer Object (`CreateNotificationRequest`) — restricts and validates what fields callers can send. |
| **Flyway** | Runs versioned SQL files (`V1__...sql`) on startup so DB schema stays in sync across laptops, `preprod`, and `production`. |
| **H2 (`MODE=PostgreSQL`)** | Lightweight in-memory Java database used only during `gradle test` so CI verifies Flyway + JPA without a live Postgres server. |
| **Mockito** | Testing library that creates fake (`mock`) repositories so unit tests verify service logic without touching a DB. |
| **CI / CD** | GitHub Actions running builds/tests/Docker/secret scans on PRs (CI) and provisioning/deploying to Railway (CD). |
| **Optimistic Locking (`@Version`)** | Prevents two concurrent buyers from overselling the same stock row by checking a row `version` column on update. |
| **Idempotency Key** | A unique UUID sent on `POST /orders/checkout` so retries/double-clicks don't create duplicate orders or double-charge. |

---

## 9. What's Done & Detailed Next Steps

### Completed
- [x] `userService`: signup, login/logout, refresh tokens, Google OAuth2, Argon2 hashing, JWT Bearer auth, Railway deployment
- [x] `festivalService` + `admin-ui`: festival CRUD, preferences, `.ics` calendar feed, Railway deployment
- [x] `notificationService` Phase A: PostgreSQL + Flyway + Gradle migration, `NotificationType` enum, `NotificationServiceTest` (5 unit tests), H2 test config (`contextLoads` + Flyway + Hibernate validation passing), dual-context `Dockerfile`, Railway & `deploy-preprod.yaml` registration (PR open)
- [x] Kashmiri Marketplace (MVP): Corrected HLD, 12-table DB schema, and full REST API contract finalized
- [x] `vendorService`: implemented on `66-vendor-service` with `NotificationClient` calling `POST /notifications`

### Next Steps for Varnit
1. **Merge & verify `notification-service` on Railway `preprod`**:
   - Once Kanjam merges `fix/notification-service-ci-railway`, confirm `Railway Config / apply` provisions `notification_db` and `notification-service`.
   - Test `deploy-preprod.yaml` and `/actuator/health`.
2. **Implement Kay's Async Job + Internal Queue on `POST /notifications` (Phase B)**:
   - Return `202 Accepted` with `{ "jobId": "...", "status": "QUEUED" }` immediately from `POST /notifications`.
   - Add a persisted `notification_jobs` table (or RabbitMQ/Redis once Kanjam/Kay confirm broker) + background worker (`@Async` / scheduled/queue listener) that writes to `notifications` and handles retries.
   - Add `GET /notifications/jobs/{jobId}` (optional status check).
3. **Secure & Harden `notificationService` User APIs (Phase B)**:
   - Add `SecurityConfig` + `JwtAuthFilter` (matching `userService` / `vendorService` with `JWT_SECRET_KEY`) on `GET /notifications`, `GET /unread-count`, `PATCH /{id}/mark-read`, `PATCH /mark-all-read`.
   - Extract `userId` from the authenticated JWT instead of trusting `?userId=...` query params.
   - Protect `POST /notifications` for internal service calls (e.g., internal service token / private Railway network).
   - Add pagination (`Pageable`) to `GET /notifications` and expand `NotificationType` (`ORDER`, `COMPLAINT`, `KYC`, `FESTIVAL`, etc.).
4. **Delivery Channels + Marketplace Build (Phase C)**:
   - Wire Email delivery (SMTP / Resend / AWS SES) and Push (Firebase FCM) inside the background job worker.
   - Pick up `inventoryService` or `cartService` using the finalized spec in [docs/marketplace-system-design.md](docs/marketplace-system-design.md).
