# Kashmiri Marketplace (MVP) — System Design, DB Schema & REST API Contract

> Captured from the team's early Excalidraw draft, Kanjam's Nov 21, 2026 sprint direction, and the **Corrected HLD, DB Schema & REST API Contract** specification.

---

## 1. MVP Scope

1. Vendor profile & user profile (user profile already exists in `userService`)
2. Product catalog showcase with inventory & delivery config (MVP scoped to 3 cities: `JAMMU`, `DELHI_NCR`, `BENGALURU`)
3. Verified vendor rating system (only for `DELIVERED` orders)
4. Complaint register (linked to `order_id` & `vendor_id`)
5. Vendor KYC verification (masked Aadhaar, PAN, GSTIN, or FSSAI)

---

## 2. Architecture: Early Draft vs. Corrected HLD

### Services in the Corrected HLD
- **Vendor Service** (`Profile, KYC, Cities, Ratings` → `Vendor DB`)
- **Inventory Service** (`Products, Images` → `Inventory Cache` + `Inventory DB` + `Inventory Object Storage (S3/R2 via Pre-signed URL)` → `CDN` for fast product image delivery)
- **Cart Service** (`Carts, Cart Items` → `Cart DB`)
- **Order & Dispute Service** (`Orders, Items, Complaints` → `Order DB` + `Payment Ledger (Razorpay / Webhook)` → `Payment DB`)
- **Notification Service** (`already exists` → receives order, KYC & complaint events → fans out notifications)

### Key Architectural Corrections Made in the Final HLD
1. **Checkout & Payment Ownership (`Order Service` instead of `Cart Service`):**
   - In the early draft, `Cart Service` talked directly to `Payment Ledger`, `Payment DB`, and `Order Service`.
   - In the corrected HLD: `Order Service` reads the cart, atomically reserves stock in `Inventory Service` (`@Version` optimistic lock) with a **15-minute TTL**, creates the order in `PENDING_PAYMENT` state, and initiates payment via `Payment Ledger`.
   - `Cart Service` no longer writes to `Payment DB`.
2. **Order History & Complaints Go Through `Order Service`:**
   - Removed the direct `Marketplace UI → Order DB` arrow. All order history and complaint register calls go through `Order & Dispute Service` APIs (not directly to the DB).
3. **Complete MVP Tables Added:**
   - Added `vendor_kyc_documents` (with masked Aadhaar/PAN/GSTIN/FSSAI), `vendor_serviceable_cities` (2–3 city delivery config), `vendor_reviews` (verified reviews), and `complaints`.
4. **Checkout & Webhook Sequence:**
   1. `Order Service` reads cart from `Cart Service`
   2. `Order Service` atomically reserves stock in `Inventory Service` (`@Version`)
   3. `Order Service` initiates payment via `Payment Ledger` (Razorpay)
   4. Razorpay webhook confirms/fails payment → `Order Service` confirms order (or releases stock), clears cart, and emits events to `Notification Service`.

---

## 3. Database Schema (`schema: marketplace`) — 12 Tables

| # | Table | Primary Key | Foreign Keys / Unique Constraints | Key Columns |
|---|---|---|---|---|
| 1 | `vendors` | `id` | `UNIQUE(user_id)` | `business_name`, `description`, `base_city`, `phone`, `status` (`PENDING_KYC`, `ACTIVE`, `SUSPENDED`), `rating_avg`, `rating_count`, `created_at`, `updated_at` |
| 2 | `vendor_kyc_documents` | `id` | `vendor_id -> vendors(id)` | `doc_type` (`MASKED_AADHAAR`, `PAN`, `GSTIN`, `FSSAI`), `masked_identifier` (last 4 digits), `storage_object_key`, `verification_status` (`PENDING`, `VERIFIED`, `REJECTED`), `rejection_reason`, `verified_at` |
| 3 | `vendor_serviceable_cities` | `id` | `vendor_id -> vendors(id)`, `UNIQUE(vendor_id, city_code)` | `city_code` (`DELHI_NCR`, `JAMMU`, `BENGALURU`), `delivery_fee_paise`, `free_delivery_above_paise`, `estimated_delivery_days` |
| 4 | `products` | `id` | `vendor_id -> vendors(id)` | `version` (optimistic lock), `name`, `description`, `category`, `price_paise`, `available_count`, `is_available`, `is_returnable`, `return_window_days`, `created_at`, `updated_at` |
| 5 | `product_images` | `id` | `product_id -> products(id)` | `cdn_url`, `display_order` |
| 6 | `carts` | `id` | `UNIQUE(user_id)`, `vendor_id -> vendors(id)` | `delivery_city`, `updated_at` |
| 7 | `cart_items` | `id` | `cart_id -> carts(id)`, `product_id -> products(id)`, `UNIQUE(cart_id, product_id)` | `quantity` |
| 8 | `orders` | `id` | `UNIQUE(order_number)`, `vendor_id -> vendors(id)` | `buyer_user_id`, `status` (`PENDING_PAYMENT`, `CONFIRMED`, `PACKED`, `SHIPPED`, `DELIVERED`, `CANCELLED`, `REFUNDED`), `delivery_city`, `shipping_address_json`, `subtotal_paise`, `delivery_fee_paise`, `total_paise`, `reservation_expires_at`, `delivered_at`, `created_at`, `updated_at` |
| 9 | `order_items` | `id` | `order_id -> orders(id)`, `product_id -> products(id)` | `product_name_snapshot`, `unit_price_paise_snapshot`, `quantity`, `is_returnable_snapshot` |
| 10 | `payment_ledger` | `id` | `order_id -> orders(id)`, `UNIQUE(idempotency_key)` | `gateway_provider`, `gateway_order_id`, `gateway_payment_id`, `type` (`CHARGE`, `REFUND`), `status` (`INITIATED`, `SUCCESS`, `FAILED`), `amount_paise`, `failure_reason`, `created_at`, `updated_at` |
| 11 | `vendor_reviews` | `id` | `UNIQUE(order_id) -> orders(id)`, `vendor_id -> vendors(id)` | `reviewer_user_id`, `rating` (`1..5`), `comment`, `created_at` |
| 12 | `complaints` | `id` | `UNIQUE(ticket_number)`, `order_id -> orders(id)`, `vendor_id -> vendors(id)` | `raised_by_user_id`, `category` (`DAMAGED_ITEM`, `WRONG_ITEM`, `LATE_DELIVERY`, `QUALITY_ISSUE`, `REFUND_REQUEST`), `description`, `evidence_image_url`, `status` (`OPEN`, `VENDOR_RESPONDED`, `ESCALATED`, `RESOLVED`, `REJECTED`), `resolution_notes`, `created_at`, `updated_at` |

> **Money convention:** All monetary amounts are stored as integer **paise** (`price_paise`, `delivery_fee_paise`, `total_paise`, `amount_paise`) to avoid floating-point rounding bugs.

---

## 4. End-to-End REST API Contract

- **Base path:** `/api/marketplace`
- **Auth:** `Authorization: Bearer <jwt>` (except `POST /payments/webhook`, which verifies `X-Razorpay-Signature`)

### 4.1 Vendor Profile, KYC & Delivery Config (`vendorService`)

| Method | Path | Description | Status Codes |
|---|---|---|---|
| `POST` | `/vendors` | Create vendor profile (`PENDING_KYC`) and serviceable cities (`DELHI_NCR`, `JAMMU`, `BENGALURU`) | `201, 400, 409` |
| `GET` | `/vendors/{vendorId}` | Fetch vendor profile, rating summary, and serviceable cities | `200, 404` |
| `PUT` | `/vendors/{vendorId}/cities` | Replace vendor's serviceable cities, delivery fees, and SLA days | `200, 403, 404` |
| `POST` | `/vendors/{vendorId}/kyc` | Submit masked Aadhaar (`XXXX-XXXX-1234`), PAN, or FSSAI metadata + object storage key | `201, 400, 403` |
| `PATCH` | `/admin/vendors/{vendorId}/kyc/{kycId}` | Admin approves/rejects KYC; sets vendor status = `ACTIVE` on approval | `200, 403, 404` |

### 4.2 Inventory & Product Catalog (`inventoryService`)

| Method | Path | Description | Status Codes |
|---|---|---|---|
| `POST` | `/media/presign` | Generate pre-signed S3/R2 upload URL + public CDN URL | `200, 400` |
| `POST` | `/vendors/{vendorId}/products` | Add product to vendor catalog (requires `vendor.status == ACTIVE`) | `201, 400, 403` |
| `PATCH` | `/vendors/{vendorId}/products/{productId}` | Update price, `availableCount`, `isAvailable`, `isReturnable`. Evicts cache | `200, 403, 404` |
| `GET` | `/products?city=DELHI_NCR&category=SAFFRON_SPICES&page=0&size=20` | List available products from active vendors delivering to `city` | `200` |
| `GET` | `/products/{productId}?city=DELHI_NCR` | Get product details, CDN images, vendor rating, and delivery fee for `city` | `200, 404` |

### 4.3 Cart Service (`cartService`)

| Method | Path | Description | Status Codes |
|---|---|---|---|
| `GET` | `/cart` | Fetch active cart with calculated subtotal and city delivery fee | `200` |
| `PUT` | `/cart/items` | Add/update item quantity in cart. Validates stock and vendor city delivery support | `200, 400, 409` |
| `DELETE` | `/cart/items/{productId}` | Remove product from cart | `200, 404` |
| `DELETE` | `/cart` | Empty cart | `204` |

### 4.4 Order Service & Payment Ledger (`orderService`)

| Method | Path | Description | Status Codes |
|---|---|---|---|
| `POST` | `/orders/checkout` | Header `Idempotency-Key`. Reserves stock (`@Version`), creates `PENDING_PAYMENT` order + `INITIATED` ledger entry, returns gateway order ID | `201, 409` |
| `POST` | `/payments/webhook` | Payment gateway callback (`X-Razorpay-Signature`). Updates `payment_ledger`, sets order `CONFIRMED` (or releases stock on failure), clears cart, triggers `notificationService` | `200, 400` |
| `GET` | `/orders/me?page=0&size=20` | Buyer order history | `200` |
| `GET` | `/orders/{orderId}` | Detailed order view with item snapshots and payment status | `200, 403, 404` |
| `GET` | `/vendors/{vendorId}/orders?status=CONFIRMED` | Vendor order fulfillment queue | `200, 403` |
| `PATCH` | `/vendors/{vendorId}/orders/{orderId}/status` | Update status (`PACKED`, `SHIPPED`, `DELIVERED`) and notify buyer | `200, 400, 403` |

### 4.5 Vendor Ratings & Complaint Register

| Method | Path | Description | Status Codes |
|---|---|---|---|
| `POST` | `/orders/{orderId}/review` | Submit 1–5 rating + comment (requires `order.status == DELIVERED`). Updates `vendor.rating_avg` & `rating_count` | `201, 400, 409` |
| `GET` | `/vendors/{vendorId}/reviews?page=0&size=20` | List verified buyer reviews for vendor | `200` |
| `POST` | `/orders/{orderId}/complaints` | Register complaint (`DAMAGED_ITEM`, `WRONG_ITEM`, `LATE_DELIVERY`, `QUALITY_ISSUE`, `REFUND_REQUEST`). Notifies vendor & admin | `201, 400` |
| `GET` | `/complaints/me` | List complaints raised by buyer or assigned to vendor | `200` |
| `PATCH` | `/complaints/{complaintId}` | Vendor/Admin updates complaint (`VENDOR_RESPONDED`, `ESCALATED`, `RESOLVED`, `REJECTED`) | `200, 403, 404` |

> **Current implementation status:** `vendorService` (Section 4.1 + 4.5 reviews) has an initial implementation on branch `66-vendor-service`. `inventoryService`, `cartService`, and `orderService` are next in line.
