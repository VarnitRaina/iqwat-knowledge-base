# Notification Service — Deep Dive

> Complete technical reference for `services/notificationService`: how it started on AWS/DynamoDB, how it migrated to PostgreSQL/Gradle/Railway, how `vendorService` integrates with it today, and the next architecture step (Kay's `202 Accepted` async job + internal queue + JWT auth).

---

## 1. Architecture Evolution

### v1 (Sept 2026 — `feature/14-dynamodb-integration`, PR #18)
- **Build & DB:** Maven (`pom.xml`), AWS DynamoDB (`user_id` partition key + `created_at` sort key).
- **Messaging & Infra:** Terraform (`infra/main.tf`) provisioning 26 AWS resources in `ap-south-1` (DynamoDB table, 4 SNS topics, 3 SQS queues + 3 DLQs, 12 SNS→SQS subscriptions) + planned Python Lambda workers (`email`, `push`, `in-app`) + AWS SES.
- **Why it changed:** The team consolidated backend hosting onto **Railway** with PostgreSQL and Gradle to keep all services consistent and easy to deploy in one project.

### v2 (Oct–Nov 2026 — `feature/notification-service-postgres` PR #44 & `fix/notification-service-ci-railway`)
- **Build:** Gradle (`build.gradle`, Spring Boot `4.1.1`, Java 21, Lombok).
- **Database:** PostgreSQL + JPA/Hibernate (`ddl-auto: validate`) + Flyway (`V1__create_notifications_table.sql`).
- **Tests:** Mockito unit tests (`NotificationServiceTest.java`) + H2 (`MODE=PostgreSQL`) integration context test (`NotificationServiceApplicationTests.java`).
- **Containers & Deployment:** Dual-context `Dockerfile` (works from repo root in CI and `services/notificationService` in Railway), registered in `.railway/railway.ts` (`notification_db` + `notification-service`) and `.github/workflows/deploy-preprod.yaml`.

---

## 2. Current File Structure (`services/notificationService`)

```text
services/notificationService/
├── .dockerignore
├── Dockerfile                                    ← Dual-context multi-stage build (Gradle → JRE 21)
├── build.gradle                                  ← Spring Boot 4.1.1, Web, Validation, Actuator, JPA, Flyway, Postgres, H2 (test)
├── settings.gradle                               ← Allows standalone Railway build (`rootProject.name = 'notificationService'`)
└── src/
    ├── main/
    │   ├── java/com/iqwat/notification/
    │   │   ├── NotificationServiceApplication.java
    │   │   ├── controller/
    │   │   │   ├── HealthController.java         ← GET /health
    │   │   │   └── NotificationController.java   ← /notifications endpoints
    │   │   ├── dto/
    │   │   │   └── CreateNotificationRequest.java← @NotBlank/@NotNull request validation
    │   │   ├── exception/
    │   │   │   ├── GlobalExceptionHandler.java   ← 404, 400 validation, 500 JSON responses
    │   │   │   └── NotificationNotFoundException.java
    │   │   ├── model/
    │   │   │   ├── Notification.java             ← JPA @Entity mapped to `notifications`
    │   │   │   └── NotificationType.java         ← Enum: INFO, ALERT, BOOKING, ANNOUNCEMENT, DONATION
    │   │   ├── repository/
    │   │   │   └── NotificationRepository.java   ← JpaRepository<Notification, UUID>
    │   │   └── service/
    │   │       └── NotificationService.java      ← Business logic + builder
    │   └── resources/
    │       ├── application.yaml                  ← Port, Postgres env vars, JPA validate, Flyway, Actuator health/info
    │       └── db/migration/
    │           └── V1__create_notifications_table.sql
    └── test/
        ├── java/com/iqwat/notification/
        │   ├── NotificationServiceApplicationTests.java ← @SpringBootTest contextLoads()
        │   └── service/
        │       └── NotificationServiceTest.java         ← 5 Mockito unit tests
        └── resources/
            └── application.yaml                         ← H2 in-memory PostgreSQL-mode datasource for CI
```

---

## 3. Database Schema (`V1__create_notifications_table.sql`)

```sql
create table if not exists notifications (
    id UUID PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    type VARCHAR(50) NOT NULL,
    title VARCHAR(255) NOT NULL,
    body TEXT NOT NULL,
    read BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_notifications_user_created ON notifications(user_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_notifications_user_read ON notifications(user_id, read);
```

- Uses `TIMESTAMP WITH TIME ZONE` (identical to PostgreSQL `TIMESTAMPTZ`, and compatible with H2 `MODE=PostgreSQL` in CI tests).
- `id` is a JPA-generated `UUID` (`@GeneratedValue(strategy = GenerationType.UUID)`).
- `user_id` is stored as `VARCHAR(255)` (`String` in Java). Services like `userService` and `vendorService` use numeric `Long` user IDs and pass `String.valueOf(userId)`.

---

## 4. Current REST Endpoints & Caller Integration

| Method | Path | Purpose | Who Calls It |
|---|---|---|---|
| `POST` | `/notifications` | Create a notification (`userId`, `type`, `title`, `body`) | Internal services (`vendorService`, future `orderService`, `festivalService`) |
| `GET` | `/notifications?userId={id}` | Fetch notifications newest-first | Frontend / Mobile app |
| `GET` | `/notifications/unread-count?userId={id}` | Unread badge count | Frontend / Mobile app |
| `PATCH` | `/notifications/{id}/mark-read` | Mark one notification as read | Frontend / Mobile app |
| `GET` | `/health` | Basic health string | Manual checks |
| `GET` | `/actuator/health` | Spring Boot health probe | Railway `healthcheck` |

### Existing Integration in `vendorService` (`upstream/66-vendor-service`)
`VendorService` already calls `notificationService` via `NotificationClient` (`RestClient`) when admin approves or rejects KYC:
- **URL config:** `${NOTIFICATION_SERVICE_URL:http://localhost:8080}` (on Railway: `http://notification-service.railway.internal:8080`)
- **Payload sent:**
  ```json
  {
    "userId": "42",
    "type": "INFO",
    "title": "Vendor KYC Approved",
    "body": "Your vendor profile 'Pampore Kong Posh Organics' is now ACTIVE."
  }
  ```
- **Current limitation:** `NotificationClient` uses `.toBodilessEntity()` inside a `try/catch` that logs a warning on failure—so if `notificationService` is unavailable during a synchronous HTTP call, the notification is lost, and callers must wait while `notificationService` processes work.

---

## 5. Target Design: Kay's `202 Accepted` Async Job + Internal Queue Pattern (Nov 28, 2026)

In Discord on Nov 28, 2026, Kay proposed keeping intra-service HTTP triggering simple without making callers block:

> *"api ko basically ye kar ki vo ussi time ek job create kar de, and job internally ek queue par kaam karta rahega, and job id and success bhej de to the caller just as soon as he calls"*

### How the Async Flow Works

```text
1. Caller (vendorService / orderService / festivalService)
   ── POST /notifications { userId, type, title, body } ──▶
2. NotificationController / NotificationJobService
   • Validates DTO (@Valid)
   • Creates a NotificationJob (jobId = UUID, status = QUEUED) and pushes to internal queue
   • Immediately responds:
       HTTP 202 Accepted
       { "jobId": "c3f8a1...", "status": "QUEUED" }
   (Caller finishes immediately—compatible with vendorService's .toBodilessEntity()!)

3. Background Worker / Queue Consumer inside notificationService
   • Picks up job from queue
   • Persists Notification row to PostgreSQL (`notifications` table)
   • Dispatches outbound channels (Email / Push) when enabled
   • Marks job COMPLETED (or retries with backoff → FAILED on max retries)
```

### Queue Backing Options
- **Option A (Zero extra infra — PostgreSQL-backed outbox/job table):** Store jobs in a `notification_jobs` table (`id`, `payload`, `status`, `attempts`, `created_at`) and process via `@Async` + scheduled poller/retry. Survives container restarts without needing another Railway service.
- **Option B (Dedicated broker — RabbitMQ or Redis on Railway):** Add a RabbitMQ or Redis service in `.railway/railway.ts`; `POST /notifications` enqueues onto the broker and `@RabbitListener` / Redis Stream consumer processes jobs (and external services can also publish directly to the broker later).

---

## 6. Security & API Improvements Still Needed (Phase B)

1. **JWT Auth on User Endpoints:**
   - Copy the `JWT_SECRET_KEY` + `JwtAuthFilter` pattern from `userService` / `vendorService`.
   - User routes (`GET /notifications`, `GET /notifications/unread-count`, `PATCH /notifications/{id}/mark-read`, `PATCH /notifications/mark-all-read`) must read `userId` from the verified JWT—never trust `?userId=` from a client query param.
   - Protect `POST /notifications` with an internal service header/key (or Railway private network restriction) so public users cannot forge system notifications.
2. **Pagination & Bulk Read:**
   - Change `GET /notifications` to return a `Page<Notification>` (`?page=0&size=20`).
   - Add `PATCH /notifications/mark-all-read`.
3. **Expand `NotificationType`:**
   - Add Marketplace & Calendar types as needed (e.g., `ORDER`, `PAYMENT`, `COMPLAINT`, `KYC`, `FESTIVAL`).
