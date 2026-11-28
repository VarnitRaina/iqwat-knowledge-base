# Matrimonial, Wedding Marketplace & Festival Service Design

> Notes from Kay, Siddharth, and Varnit's architecture sketches and Discord discussions (Oct–Nov 2026), plus the implemented `festivalService` & `admin-ui`.

---

## 1. App MVP Pillars (From Architecture Notes)

1. Calendar sync (`festivalService` + `admin-ui`)
2. Matrimonial (basic version)
3. Wedding marketplace (caterer, guru, venue)
4. Community event creation (basic version)
5. Tekni matching service within the matrimonial service
6. Blogs

---

## 2. Matrimonial Service & Wedding Marketplace (Planned)

### Product Inspiration (Discord Nov 9–16, 2026)
- Kay initially referenced a Hinge staff-level system design; Siddharth and Varnit agreed **Shaadi.com / Jeevansathi** is a closer product model for the KP community matrimonial flow.

### Core Features & Decisions
1. **Profile matching (MAJOR task):**
   - Stage 1 (MVP): Location, gender, and basic filters.
   - Stage 2: Interest matching + **Tekni matching service** (`tekni` table with `userId` foreign key).
   - Separate matrimonial profile from the base app login profile in `userService`.
2. **Wedding Marketplace Service:**
   - Companion service alongside Matrimonial for **caterers, gurus, and venues** (frontend task: collect photographer shots of venues).
3. **Payment Ledger & Pricing Ideas (MAJOR task):**
   - Base app usage: 2-month free trial, then **100 INR/month** (discounts later).
   - Matrimonial (user-facing):
     - Profile matching: **1500 INR / 3 months**
     - Wedding marketplace: **3000 INR / 3 months**
     - Combined pack: **4000 INR / 3 months**
   - Matrimonial (vendor-facing): to be designed later.
4. **Explicitly Deferred (Not in MVP v1):**
   - In-app chat
   - Profile creation limit

### Matrimonial HLD Components
```text
App ──▶ Matrimonial Service
          ├──▶ Matrimonial Metadata DB
          │      Tables:
          │        1. Profile
          │        2. Visited profiles buffer (avoid re-showing visited profiles immediately)
          │        3. Matches table
          │        4. Tekni table (userId FK)
          │        5. user_object_metadata
          ├──▶ Object Storage (pics, videos of person) ──▶ CDN
          └──▶ user_matches_count Cache ◀── CRON TTL Job (checks daily match count & resets at end of day)
```

---

## 3. Festival & Calendar Service (Implemented on `main`)

- **Service:** `services/festivalService` (`com.festival.festivalservice`, Spring Boot 4.1.1, Gradle, PostgreSQL `calendar_db`, Flyway V1–V3).
- **Admin UI:** `services/admin-ui/calendar-events` (React 19, talks to `http://festival-service.railway.internal:8080`).
- **Confluence Doc:** `https://yiqwat.atlassian.net/wiki/spaces/SD/pages/196757/Festival+Service+System+Design`

### Implemented Tables (Flyway Migrations)
- `V1__create__festivals__table.sql` — Festivals catalog
- `V2__create_user_festival_preference_table.sql` — User festival preferences
- `V3__create_user_calendar_feed_table.sql` — Subscription tokens for `.ics` calendar feeds

### Implemented Endpoints
- `/api/festival` — `POST /create`, `GET /all`, `PATCH /update`, `GET /health`
- `/api/user-festival` — `POST /{id}`, `PATCH /user/{userId}/festival/{festivalId}`
- `/api/calendar` — `POST /subscribe`, `POST /user/{userId}/rotate-token`, `GET /{token}.ics` (iCalendar feed consumed by Google/Apple Calendar)
