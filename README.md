# iqwat — Project Knowledge Base

> **iqwat** is a Kashmiri Pandit (KP) community app built by Varnit, Kanjam, and Siddharth, with Kay as the project lead. This document captures every architectural decision, concept learned, and technical detail from building the notification service.

## Quick Start — Clone Both Repos

```bash
# Knowledge base (this repo) — architecture docs, concepts, decisions
git clone https://github.com/VarnitRaina/iqwat-knowledge-base.git

# Codebase backup — full source code snapshot
git clone https://github.com/VarnitRaina/iqwat-codebase.git
```

---

## Table of Contents

1. [Team & Roles](#team--roles)
2. [Project Architecture](#project-architecture)
3. [Notification Service — Complete Guide](#notification-service--complete-guide)
4. [Core Java/Spring Boot Concepts](#core-javaspring-boot-concepts)
5. [AWS Services Explained](#aws-services-explained)
6. [Terraform — Infrastructure as Code](#terraform--infrastructure-as-code)
7. [Code Walkthrough — Every File Explained](#code-walkthrough--every-file-explained)
8. [API Endpoints](#api-endpoints)
9. [Data Flow Diagrams](#data-flow-diagrams)
10. [Git Workflow & PR Process](#git-workflow--pr-process)
11. [Decisions & Trade-offs](#decisions--trade-offs)
12. [Issues & Fixes Log](#issues--fixes-log)
13. [What's Done & What's Pending](#whats-done--whats-pending)
14. [Glossary](#glossary)

---

## Team & Roles

| Name | Role | Service |
|------|------|---------|
| Kay | Project Lead | Architecture decisions, infra guidance |
| Kanjam | Backend Developer | User Service (Spring Boot + PostgreSQL + Gradle) |
| Siddharth | Backend Developer | Review & support |
| Varnit | Backend Developer | Notification Service (Spring Boot + DynamoDB + Maven) |

**Key decision by Kay:** Each service repo should have its own Terraform config. Don't centralize infra — keep it per-service.

---

## Project Architecture

```
iqwat/
├── services/
│   ├── userService/          ← Kanjam (Gradle, PostgreSQL, Flyway)
│   │   ├── src/main/java/com/iqwat/user/
│   │   ├── build.gradle
│   │   └── infra/
│   │
│   └── notificationService/  ← Varnit (Maven, DynamoDB, AWS SDK)
│       ├── src/main/java/com/iqwat/notification/
│       ├── pom.xml
│       ├── infra/            ← Terraform (SNS, SQS, DynamoDB, Lambda)
│       └── lambdas/          ← Python Lambda workers (in progress)
│
├── .gitignore
└── settings.gradle
```

### High-Level Flow

```
Mobile/Web App
    │
    ▼
┌─────────────────────────────────┐
│  User Service (Kanjam)          │
│  POST /api/users/signup         │
│  Spring Boot + PostgreSQL       │
└─────────────────────────────────┘
    │
    │ (API call or SNS publish)
    ▼
┌─────────────────────────────────────────────────────────┐
│  Notification Service (Varnit)                          │
│  POST /notifications                                    │
│  Spring Boot + DynamoDB                                 │
│                                                         │
│  Saves to DynamoDB → Publishes to SNS                   │
│                        │                                │
│                        ▼ (fan-out)                      │
│              ┌─────────┼──────────┐                     │
│              ▼         ▼          ▼                     │
│         email-queue  push-queue  in-app-queue           │
│              │         │          │                     │
│              ▼         ▼          ▼                     │
│         Lambda      Lambda     Lambda                   │
│         (email)     (push)     (in-app)                 │
│              │         │          │                     │
│              ▼         ▼          ▼                     │
│           AWS SES   Firebase   Already                  │
│                     (future)   in DynamoDB              │
└─────────────────────────────────────────────────────────┘
```

---

## Notification Service — Complete Guide

### Tech Stack

| Technology | Purpose |
|-----------|---------|
| **Java 21** | Programming language |
| **Spring Boot 4.1.1** | Backend framework (REST APIs, dependency injection) |
| **Maven** | Build tool (dependency management, compilation) |
| **Lombok** | Auto-generates getters, setters, constructors, builders |
| **AWS DynamoDB** | NoSQL database for notification storage |
| **AWS SNS** | Pub/sub — publishes notifications to topics |
| **AWS SQS** | Message queues — buffers messages for Lambda workers |
| **AWS Lambda** | Serverless workers — processes queued notifications |
| **AWS SES** | Email delivery service |
| **Terraform** | Infrastructure as Code — defines all AWS resources |

### Why DynamoDB over PostgreSQL?

Notifications have a simple access pattern:
- "Get all notifications for user X, sorted by time" → perfect for partition key (user_id) + sort key (created_at)
- No complex joins needed
- PAY_PER_REQUEST billing — $0 when idle, auto-scales
- PostgreSQL works too but DynamoDB is more natural for this access pattern

### Project Structure

```
notificationService/
├── infra/                          ← Terraform (AWS infrastructure)
│   ├── main.tf                     ← defines all 26 AWS resources
│   ├── variables.tf                ← region, environment variables
│   └── outputs.tf                  ← prints ARNs/URLs after terraform apply
│
├── pom.xml                         ← Maven dependencies
│
└── src/main/
    ├── resources/
    │   └── application.yaml        ← app config (region, table name, topic ARN)
    │
    └── java/com/iqwat/notification/
        ├── NotificationServiceApplication.java  ← app entry point
        ├── config/
        │   ├── DynamoDbConfig.java              ← DynamoDB client beans
        │   └── SnsConfig.java                   ← SNS client bean
        ├── model/
        │   └── Notification.java                ← DynamoDB entity
        ├── dto/
        │   └── CreateNotificationRequest.java   ← validated input filter
        ├── exception/
        │   ├── NotificationNotFoundException.java
        │   └── GlobalExceptionHandler.java
        ├── controller/
        │   ├── NotificationController.java      ← REST endpoints
        │   └── HealthController.java
        ├── service/
        │   └── NotificationService.java         ← business logic
        └── repository/
            └── NotificationRepository.java      ← DynamoDB data access
```

---

## Core Java/Spring Boot Concepts

### Layered Architecture (Universal Pattern)

```
Browser/Postman → Controller → Service → Repository → Database
                   (HTTP)      (Logic)   (Data)       (Storage)
```

This pattern is used in EVERY backend framework worldwide:
- Spring Boot (Java): Controller → Service → Repository → DB
- Django (Python): View → Service → Model → DB
- Express (Node.js): Route → Service → Repository → DB
- Rails (Ruby): Controller → Service → Model → DB

**Why layers?** Each layer has one job. Change one, the others don't break. Switch from DynamoDB to PostgreSQL? Only change Repository. Add a business rule? Only change Service.

### Dependency Injection

Instead of manually creating objects with `new`, Spring creates them and passes them via constructors:

```java
// WITHOUT dependency injection (manual, messy)
public class NotificationController {
    public NotificationController() {
        DynamoDbClient client = DynamoDbClient.builder().build();
        DynamoDbEnhancedClient enhanced = DynamoDbEnhancedClient.builder().build();
        DynamoDbTable<Notification> table = enhanced.table(...);
        NotificationRepository repo = new NotificationRepository(table);
        NotificationService service = new NotificationService(repo);
        // nightmare — every class builds the entire chain
    }
}

// WITH dependency injection (Spring handles it)
public class NotificationController {
    public NotificationController(NotificationService service) {
        this.service = service;  // Spring passes a ready-made service
    }
}
```

### Beans — Objects on Spring's Shelf

A Bean is just a Java object that Spring created and manages. Spring stores them on a "shelf" (its internal container) and passes them to whoever needs them.

```
Spring's shelf at startup:
┌──────────────────────────────────────────────────┐
│ DynamoDbClient         → raw AWS connection       │
│ DynamoDbEnhancedClient → smart client             │
│ DynamoDbTable          → handle to specific table  │
│ SnsClient              → SNS publisher             │
│ NotificationRepository → data access               │
│ NotificationService    → business logic            │
│ NotificationController → HTTP handler              │
└──────────────────────────────────────────────────┘
```

### @Component vs @Bean

Both put objects on Spring's shelf. The difference:

| | @Component | @Bean |
|---|---|---|
| Goes on | Your own classes | Methods in @Configuration classes |
| When | You wrote the class, can annotate it | Library class, can't edit it |
| Example | `@Service public class NotificationService` | `@Bean public SnsClient snsClient()` |

Variants of @Component:
- `@RestController` — handles HTTP requests
- `@Service` — business logic
- `@Repository` — data access
- `@Configuration` — creates Beans for others

### `private final` — Why We Use It

```java
private final NotificationRepository repository;
```

- `private` — only this class can access the variable (protection from outside)
- `final` — set once in constructor, can never be reassigned (protection from inside)

**Rule:** Whenever a class receives something through its constructor that it needs forever → `private final`.

### Constructors in Our Project

Every constructor follows the same pattern:

```java
// 1. Declare what you need
private final NotificationRepository repository;

// 2. Receive it (Spring passes it)
public NotificationService(NotificationRepository repository) {
    // 3. Store it
    this.repository = repository;
}

// 4. Use it anywhere in the class
public List<Notification> getNotifications(String userId) {
    return repository.findByUserId(userId);
}
```

`this.repository = repository` — `this` means "this class I'm inside". It distinguishes the class variable from the constructor parameter when they have the same name.

### `@Value` — Reading Config

```java
@Value("${aws.region}")
private String awsRegion;  // gets "ap-south-1" from application.yaml
```

Connects your YAML config file to Java code. Change the config, change the behavior — no recompilation.

### Lombok Annotations

| Annotation | What it generates |
|-----------|-------------------|
| `@Data` | getters, setters, toString, equals, hashCode |
| `@Builder` | `.builder().field(value).build()` pattern |
| `@NoArgsConstructor` | empty constructor `new Notification()` |
| `@AllArgsConstructor` | constructor with all fields |

**Important:** For `Boolean` fields, `@Data` generates `getRead()`. For primitive `boolean`, it generates `isRead()`. We use `Boolean` (capital B) because DynamoDB can have null values.

### DTOs — Data Transfer Objects

A DTO filters what the user can send. Without it, users could set `id`, `read`, `createdAt` — fields YOU should control.

```
What user sends:          DTO allows:              You build:
{                         {                        {
  "userId": "x",    →      "userId": "x",    →     "userId": "x",
  "title": "Hi",    →      "title": "Hi",    →     "title": "Hi",
  "id": "hacked",   →      BLOCKED ❌               "id": "random-uuid",     ← you
  "read": true,     →      BLOCKED ❌               "read": false,            ← you
}                         }                        }
```

### Global Exception Handler

Catches all exceptions across the app, returns clean JSON instead of ugly stack traces:

```
NotificationNotFoundException → { "error": "Notification not found", "status": 404 }
ValidationException          → { "error": "[title: title is required]", "status": 400 }
Everything else              → { "error": "Something went wrong", "status": 500 }
```

---

## AWS Services Explained

### DynamoDB

NoSQL key-value database. Each row has:
- **Partition key** (user_id) — "which group?" (all of Varnit's notifications)
- **Sort key** (created_at) — "what order?" (newest first)

```
| user_id (PK)  | created_at (SK)      | title     | read  |
|---------------|----------------------|-----------|-------|
| varnit123     | 2026-09-24T10:00:00Z | Welcome   | false |
| varnit123     | 2026-09-24T15:30:00Z | Reminder  | true  |
| kanjam456     | 2026-09-24T12:00:00Z | Hello     | false |
```

To find a specific row, you need BOTH keys (userId + createdAt). This is why `markAsRead` takes two parameters.

### SNS (Simple Notification Service)

Pub/sub messaging. You publish ONE message to a topic, SNS delivers it to ALL subscribers (our 3 SQS queues). This is "fan-out" — one publish, three deliveries.

### SQS (Simple Queue Service)

Message queues. Messages sit in the queue until a worker (Lambda) reads and processes them. If the worker fails, the message reappears after 60 seconds. After 3 failures, it moves to the Dead Letter Queue (DLQ) for investigation.

### Lambda

Serverless functions. No server to manage — code runs only when triggered. We trigger Lambdas from SQS queues. $0 when not running.

### SES (Simple Email Service)

Email delivery. Sends actual emails. In sandbox mode (default), can only send to verified email addresses.

### How They Wire Together

```
Spring Boot publishes to SNS topic
    → SNS fans out to 3 SQS queues (email, push, in-app)
        → Each queue triggers a Lambda worker
            → email Lambda sends email via SES
            → push Lambda sends push notification (Firebase, future)
            → in-app Lambda — notification already in DynamoDB, just logs
```

---

## Terraform — Infrastructure as Code

Instead of clicking through AWS Console, you define resources in `.tf` files and run `terraform apply`. One command creates everything.

### Commands

```bash
terraform init     # download provider plugins (run once)
terraform plan     # preview what will be created (dry run)
terraform apply    # actually create the resources
terraform destroy  # delete everything (careful!)
```

### Resources Created (26 total)

| Resource | Count | Names |
|----------|-------|-------|
| DynamoDB table | 1 | dev-iqwat-notifications |
| SNS topics | 4 | dev-iqwat-events, donations, bookings, announcements |
| SQS queues | 3 | dev-iqwat-email-queue, push-queue, in-app-queue |
| SQS DLQs | 3 | dev-iqwat-email-dlq, push-dlq, in-app-dlq |
| SQS policies | 3 | allow SNS → SQS |
| SNS subscriptions | 12 | 4 topics × 3 queues |

### Key Config Values

- Region: `ap-south-1` (Mumbai)
- Environment prefix: `dev`
- DynamoDB billing: PAY_PER_REQUEST ($0 when idle)
- SQS visibility timeout: 60 seconds
- SQS message retention: 4 days
- DLQ message retention: 14 days
- Max receive count: 3 (then → DLQ)

---

## Code Walkthrough — Every File Explained

### pom.xml (Maven Build File)

```
POM = Project Object Model
```

Maven's config file. Tells Maven:
1. Who is this project? (groupId, artifactId, version)
2. What libraries does it need? (dependencies)
3. How to build it? (plugins)

**Dependencies added:**
- `spring-boot-starter-web` — REST API support
- `spring-boot-starter-actuator` — health monitoring
- `spring-boot-starter-validation` — @NotBlank, @Valid
- `lombok` — auto-generates getters/setters
- `dynamodb-enhanced` — DynamoDB Java SDK
- `sns` — SNS Java SDK

### application.yaml

Config file read by Spring Boot at startup. Contains AWS region, DynamoDB table name, SNS topic ARN. Uses `${ENV_VAR:default}` syntax for environment-specific values.

### DynamoDbConfig.java

Creates 3 Beans (objects on Spring's shelf):
1. `DynamoDbClient` — raw connection to AWS
2. `DynamoDbEnhancedClient` — wraps raw client, adds Java object mapping
3. `DynamoDbTable<Notification>` — handle to your specific table

Chain: raw connection → smart connection → specific table

### SnsConfig.java

Creates 1 Bean:
- `SnsClient` — connection to AWS SNS for publishing messages

### Notification.java (Model)

The entity class. Maps to DynamoDB rows. Key annotations:
- `@DynamoDbBean` — tells SDK "this class maps to a table"
- `@DynamoDbPartitionKey` on `getUserId()` — "user_id is the partition key"
- `@DynamoDbSortKey` on `getCreatedAt()` — "created_at is the sort key"
- `@DynamoDbAttribute("user_id")` — "Java says userId, DynamoDB says user_id"

### CreateNotificationRequest.java (DTO)

Only 4 fields: userId, type, title, body. Each has `@NotBlank` validation. No id, read, or createdAt — those are controlled by the server.

### NotificationRepository.java

Talks to DynamoDB. Key methods:
- `findByUserId(userId)` — query by partition key, returns all notifications for that user
- `findByUserIdAndCreatedAt(userId, createdAt)` — exact row lookup using both keys
- `save(notification)` — `table.putItem(notification)`
- `update(notification)` — `table.updateItem(notification)`
- `countUnreadByUserId(userId)` — query + filter for unread count

### NotificationService.java

Business logic layer:
- `getNotifications(userId)` — pass-through to repository
- `markAsRead(userId, createdAt)` — find notification, set read=true, update in DB
- `getUnreadCount(userId)` — pass-through to repository
- `createNotification(notification)` — save to DynamoDB (+ SNS publish, in progress)

### NotificationController.java

REST endpoints:
- `GET /notifications?userId=x` — list notifications
- `PATCH /notifications/mark-read?userId=x&createdAt=y` — mark as read
- `GET /notifications/unread-count?userId=x` — badge count
- `POST /notifications` — create (uses DTO + @Valid)

### HealthController.java

Simple `GET /health` → "Notification Service is running"

### NotificationNotFoundException.java

Custom exception extending RuntimeException. Thrown when a notification isn't found by userId + createdAt.

### GlobalExceptionHandler.java

`@RestControllerAdvice` — catches exceptions globally:
- `NotificationNotFoundException` → 404 JSON
- `MethodArgumentNotValidException` → 400 JSON (validation errors)
- `Exception` → 500 JSON (catch-all)

---

## API Endpoints

### POST /notifications
Create a notification.

```
Body:
{
    "userId": "varnit123",
    "type": "info",
    "title": "Welcome to iqwat",
    "body": "Your notification service is live!"
}

Response: 200 OK
{
    "id": "551b7764-...",
    "userId": "varnit123",
    "type": "info",
    "title": "Welcome to iqwat",
    "body": "Your notification service is live!",
    "read": false,
    "createdAt": "2026-09-24T13:32:27.527547Z"
}
```

### GET /notifications?userId=varnit123
Get all notifications for a user.

### PATCH /notifications/mark-read?userId=varnit123&createdAt=2026-09-24T13:32:27.527547Z
Mark a notification as read. Needs both userId AND createdAt (DynamoDB composite key).

### GET /notifications/unread-count?userId=varnit123
Returns the unread count (number). Powers the bell icon badge.

### GET /health
Health check. Returns "Notification Service is running".

---

## Data Flow Diagrams

### Creating a Notification

```
POST /notifications { "userId":"varnit123", "title":"Welcome" }
    │
    ▼
Controller: @Valid validates DTO → all fields present? ✅
    │        Builds Notification object (adds id, read=false, createdAt)
    ▼
Service: repository.save(notification)
    │
    ▼
Repository: table.putItem(notification)
    │        SDK calls getters → converts to DynamoDB format → HTTPS to AWS
    ▼
DynamoDB: row stored { user_id, created_at, title, body, read, id, type }
    │
    ▼
Response travels back: DynamoDB → Repository → Service → Controller → User
```

### Fetching Notifications

```
GET /notifications?userId=varnit123
    │
    ▼
Controller → Service → Repository
    │
    ▼
Repository: QueryConditional.keyEqualTo("varnit123")
    │         table.query(condition) → DynamoDB returns all matching rows
    ▼
Response: [ { notification1 }, { notification2 }, ... ]
```

### Error Handling

```
PATCH /notifications/mark-read?userId=varnit123&createdAt=wrong-date
    │
    ▼
Controller → Service → Repository
    │
    ▼
Repository: table.getItem(key) → null (not found)
    │
    ▼
Service: .orElseThrow() → throws NotificationNotFoundException
    │
    ▼
GlobalExceptionHandler → { "error": "Notification not found", "status": 404 }
```

### Spring Boot Startup (Bean Wiring)

```
1. Scans com.iqwat.notification.* for annotated classes
2. Reads application.yaml → injects @Value fields
3. Creates Beans bottom-up:
   DynamoDbClient → DynamoDbEnhancedClient → DynamoDbTable
   SnsClient
   NotificationRepository(table) → NotificationService(repo, sns) → NotificationController(service)
4. All wired. Listening on port 8080.
```

---

## Git Workflow & PR Process

### Branch Strategy

```
main                              ← stable, merged PRs only
├── feature/notification-service-initialisation    ← initial setup (PR #12, closed)
├── feature/14-dynamodb-integration                ← DynamoDB + error handling + SNS (PR #18, open)
```

### PR Process

1. Create feature branch from main
2. Make changes, commit with descriptive message
3. Push to origin
4. Create PR via `gh pr create`
5. Request reviews from team
6. Address review comments
7. Merge to main

### GitHub Issues Structure

```
#13 Implementation of notification service (Parent)
├── #14 DynamoDB integration ✅
├── #15 Error handling, validation & DTOs ✅
├── #16 Terraform apply — provision AWS resources ✅
└── #17 Lambda workers — email, push, in-app (IN PROGRESS)
```

---

## Decisions & Trade-offs

| Decision | Chosen | Alternative | Why |
|----------|--------|-------------|-----|
| Database | DynamoDB | PostgreSQL | Access pattern (user_id + timestamp) fits perfectly, $0 idle |
| Build tool | Maven | Gradle | Spring Initializr default; migration to Gradle planned for consistency with userService |
| Lambda language | Python | Java | Simpler, no cold-start delay, fewer lines for worker functions |
| ID generation | UUID | ULID/Snowflake | DynamoDB key is userId+createdAt, not id; id is secondary |
| Config format | YAML | Properties | Nested structure, cleaner for multiple AWS configs |
| boolean type | Boolean (object) | boolean (primitive) | DynamoDB can have null; Boolean handles null safely |
| Endpoint name | /mark-read | /read | "read" sounds like a GET call (Kanjam's review) |

---

## Issues & Fixes Log

| Issue | Cause | Fix |
|-------|-------|-----|
| Spring Boot 4.0.8.RELEASE not found | Not on Maven Central yet | Changed to 4.1.1 |
| spring-boot-starter-webmvc not found | Artifact name changed in 4.x | Use spring-boot-starter-web |
| 404 on /health | HealthController.java was empty | Added code to the file |
| JSON parse error "Cannot map null into boolean" | `boolean read` can't be null | Changed to `Boolean read` |
| `isRead()` not found after Boolean change | Lombok: `Boolean` → `getRead()`, `boolean` → `isRead()` | Changed to `getRead()` |
| 405 Method Not Allowed on POST | Missing `@PostMapping` method | Added create() method |
| Server running old code | No auto-reload without devtools | Restart server after changes |
| Terraform not in Homebrew | HashiCorp pulled it | `brew tap hashicorp/tap` |
| NotificationRepository wrong package | File in wrong directory | Moved to correct path |
| Broken lines in GlobalExceptionHandler | Pasting split long lines | Rewrote with proper formatting |
| `sofrware.amazon.awssdk` typo | Typo in pom.xml groupId | Fixed to `software` |
| `QueryCondtional` typo | Missing 'i' in class name | Fixed to `QueryConditional` |
| `notfication` typo | Missing 'i' in variable name | Fixed to `notification` |

---

## What's Done & What's Pending

### Completed
- [x] Spring Boot project setup (Maven, Java 21)
- [x] REST API endpoints (GET, POST, PATCH)
- [x] In-memory ArrayList storage (initial version)
- [x] DynamoDB integration (replaced ArrayList)
- [x] DynamoDB annotations (partition key, sort key)
- [x] DynamoDbConfig (3 beans: client → enhanced → table)
- [x] Custom exceptions (NotificationNotFoundException)
- [x] Global exception handler (404, 400, 500)
- [x] DTO with validation (CreateNotificationRequest + @NotBlank)
- [x] Endpoint rename (/read → /mark-read)
- [x] Terraform infra (26 AWS resources created)
- [x] SNS SDK dependency + SnsConfig bean
- [x] application.yaml with SNS topic ARN
- [x] AWS credentials configured (IAM user Varnit)
- [x] API tested end-to-end on Postman against live DynamoDB
- [x] PR #18 created with all changes

### In Progress
- [ ] SNS publishing in NotificationService.createNotification()
- [ ] Python Lambda workers (email, push, in-app)
- [ ] Lambda Terraform resources (IAM role, functions, event source mappings)
- [ ] SES email verification

### Future
- [ ] Migrate Maven → Gradle (Kanjam's review)
- [ ] Move HealthController into NotificationController (Kanjam's review)
- [ ] Replace UUID with ULID/Snowflake (Kanjam's review)
- [ ] Push notification integration (Firebase)
- [ ] CI/CD for Lambda services (Issue #6)
- [ ] Staging environment discussion (Railway vs AWS for pre-prod)

---

## Glossary

| Term | Meaning |
|------|---------|
| **Bean** | A Java object managed by Spring. Created once, stored on Spring's "shelf", available everywhere via constructor injection. |
| **DI (Dependency Injection)** | Spring creates objects and passes them to constructors automatically, instead of you using `new`. |
| **DTO** | Data Transfer Object — a class that filters what data the user can send. |
| **DLQ** | Dead Letter Queue — where failed SQS messages go after max retries. |
| **Fan-out** | One SNS publish delivers to multiple SQS queues. |
| **Partition Key** | DynamoDB's primary grouping key (user_id). |
| **Sort Key** | DynamoDB's ordering key within a partition (created_at). |
| **Composite Key** | Partition key + sort key together uniquely identify a row. |
| **@Component** | Annotation for YOUR classes — Spring creates and manages them. |
| **@Bean** | Annotation for METHODS — creates objects from library classes Spring can't annotate. |
| **@Configuration** | A class whose only job is creating @Bean objects. |
| **@Valid** | Tells Spring to validate the request body before running the method. |
| **@NotBlank** | Validation — field must not be null or empty string. |
| **@RestControllerAdvice** | Global exception handler — catches errors from all controllers. |
| **@Value** | Injects a value from application.yaml into a Java variable. |
| **Terraform** | Infrastructure as Code — define AWS resources in .tf files, create with `terraform apply`. |
| **Cold start** | First Lambda invocation is slow (JVM startup for Java). Python doesn't have this issue. |
| **PAY_PER_REQUEST** | DynamoDB billing mode — $0 when idle, pay only for reads/writes. |
| **IAM** | Identity and Access Management — AWS user/permission system. |
| **ARN** | Amazon Resource Name — unique ID for any AWS resource. |
| **Maven** | Java build tool. Config in pom.xml. Commands: `./mvnw compile`, `./mvnw spring-boot:run`. |
| **Gradle** | Java build tool. Config in build.gradle. Commands: `./gradlew build`, `./gradlew bootRun`. |

---

## AWS Account Details

- **Account ID:** 089475199150
- **Sign-in URL:** https://089475199150.signin.aws.amazon.com/console
- **Region:** ap-south-1 (Mumbai)
- **IAM Users:** Varnit, Kanjam, Siddharth

---

## GitHub

- **Main repo:** https://github.com/kanjambhatlidhoo/iqwat
- **Open PR:** https://github.com/kanjambhatlidhoo/iqwat/pull/18
- **Active branch:** `feature/14-dynamodb-integration`

---

*Last updated: September 2026*
