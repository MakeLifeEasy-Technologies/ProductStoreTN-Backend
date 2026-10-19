# MakeLifeEasy Product Store — Backend API Handoff

**Audience:** Python / FastAPI backend team  
**Purpose:** agree the API contract for the Node.js served Product Store frontend. This is a proposal for review, not a claim that the routes or business rules already exist.

The frontend is currently a UI preview. It has shopper, seller, rider, and API-issued admin views; a Tamil Nadu district picker; a local product discovery feed; seller plan cards; image/video product posts; profiles; follows; messages; and a preview bag. Checkout and delivery UI are represented as next-step flows. The frontend currently makes only a few placeholder API calls, listed in [Current frontend integration](#current-frontend-integration).

The existing database reference is [MakeLifeEasy_All_Database_Tables_Detailed.md](./MakeLifeEasy_All_Database_Tables_Detailed.md). Use its UUID IDs, `districts` seed data, paise amounts, and database constraints as the starting point.

---

## 1. Runtime configuration and secrets

The API base URL and PostgreSQL credentials are deployment configuration, not source code or database content. Supply each value through its own environment variable or secret-manager binding. The operator will provide the actual values separately; this handoff intentionally contains no live credentials.

| Variable | Supplied by | Purpose |
| --- | --- | --- |
| `API_BASE_URL` | Frontend deployment | Public HTTPS origin plus API prefix, e.g. `https://api.example.com/api/v1`; the Node app injects it into `/runtime-config.js`. |
| `DATABASE_HOST` | Deployment secret/config | PostgreSQL host. |
| `DATABASE_PORT` | Deployment config | PostgreSQL port; normally `5432`. |
| `DATABASE_NAME` | Deployment config | Application database name. |
| `DATABASE_USER` | Deployment secret/config | Dedicated least-privilege application role. |
| `DATABASE_PASSWORD` | Secret manager/environment | Password for that PostgreSQL role. Never commit it or include it in client-side runtime config. |
| `APP_ENCRYPTION_KEY` | Secret manager/environment | Dedicated key used only by the application’s explicit field-encryption feature. It is separate from the database password and must not be derived from, reused as, or used to encrypt the database password. |
| `FRONTEND_ORIGINS` | Deployment config | Exact allowed browser origins, comma-separated if there are multiple. |

The backend builds its PostgreSQL connection from the database variables (or an equivalent secret-injected `DATABASE_URL`). If a URL is used, construct it in the process at runtime and never log it because it contains credentials. Require TLS for remote PostgreSQL connections. Keep `APP_ENCRYPTION_KEY` out of browser code, API responses, logs, and the database; document which fields are encrypted and use authenticated encryption with a versioned format. Passwords used for user login are one-way hashed with Argon2id or bcrypt, not encrypted. See [Environment and deployment handoff](./ProductStore_Python_Environment_Deployment_Handoff.md).

## 2. Decisions to confirm with the frontend team

Please review and return:

1. The development and production **API base URLs**.
2. Whether browser authentication uses **HttpOnly cookies** or bearer access/refresh tokens. Cookie auth is preferred for this web UI; it already sends `credentials: "include"`.
3. The final request/response field naming convention (`snake_case` is recommended for the API; the frontend can map it to camelCase).
4. Seller plan fees, commission basis points, radius/district coverage, delivery availability, and which features include packing or eKart handoff. Current plan cards are illustrative.
5. Whether buyers can check out as guests or must sign in.
6. Media storage provider and upload protocol (recommended: short-lived presigned uploads, with media metadata stored by the API).
7. Messaging transport: REST polling initially, or WebSocket/SSE for live updates.
8. How phone/email verification, rider verification, refunds, and payment provider callbacks are handled.

The UI should consume the plan catalogue and district catalogue from the API. Avoid duplicating those as permanent frontend business rules.

---

## 3. Base conventions

- Base path: `/api/v1` (suggested). FastAPI OpenAPI document at `/openapi.json`; Swagger UI at `/docs` in development.
- JSON over HTTPS in production. UTF-8.
- UUID strings for entity IDs.
- Timestamps as ISO 8601 UTC, for example `2026-10-19T10:20:30Z`.
- Money is integer **paise** in API and database payloads. The UI formats INR; do not send floating-point rupees for order totals.
- District IDs are the seeded `districts.id` values. Return both `id` and `name_en`; optionally include `name_ta` and `code`.
- Pagination: `limit` (default 24, max 100) and opaque `cursor`; respond with `items` and `next_cursor`.
- Sort/filter results on the server for discovery, seller catalog, and inbox lists.
- Use a consistent error object:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be validated.",
    "fields": { "price_paise": "Must be greater than zero." },
    "request_id": "req_..."
  }
}
```

Suggested status codes: `200` read/update, `201` created, `204` deleted/logout when no body, `400` invalid state, `401` unauthenticated, `403` role/policy denied, `404` unavailable or not visible, `409` conflict/duplicate/idempotency mismatch, `422` schema validation, `429` rate limit.

---

## 4. Roles and access control

### Global account roles

- `buyer`: browse, follow, save, message sellers, maintain addresses/cart, place and review own orders.
- `seller`: all buyer features plus manage their seller profile, locations, products, inventory, seller plan, orders, and eligible messages.
- `rider`: delivery-partner application/profile, service areas, assigned deliveries, status updates, and delivery history.
- `admin`: explicitly granted by operations; manage sellers, plans, districts, delivery rules, moderation, and operational views. Never allow public self-signup as admin.

### Seller team roles

Use the existing `seller_members.role` values: `owner`, `manager`, `catalog`, `fulfillment`, `finance`. Define permissions server-side. A seller member can access only the seller IDs to which they belong. The UI may hide controls, but API authorization is authoritative on every request.

### Minimum policy matrix

| Capability | Buyer | Seller/team | Rider | Admin |
| --- | --- | --- | --- | --- |
| Public active catalog, public profiles, plan catalogue, active districts | Yes | Yes | Yes | Yes |
| Edit own buyer profile/addresses, own cart/orders | Yes | Yes | Yes | Yes |
| Create/edit seller products and stock | No | Owner/manager/catalog | No | Yes |
| See and process seller orders | No | Owner/manager/fulfillment | Assigned delivery fields only | Yes |
| Seller finances/payouts | No | Owner/finance | No | Yes |
| Message conversation participant | Yes | Yes | Only when participant/operationally required | Moderation policy |
| View/update assigned delivery | No | Limited seller fulfillment | Assigned rider | Yes |
| Approve sellers/riders, edit plan/rules | No | No | No | Yes |

For inactive, suspended, or pending accounts, return explicit states and enforce restrictions server-side.

---

## 5. Authentication and account lifecycle

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `POST` | `/auth/signup` | Public | Create buyer, seller applicant, or rider applicant |
| `POST` | `/auth/login` | Public | Start authenticated session |
| `POST` | `/auth/logout` | Authenticated | Revoke session |
| `GET` | `/auth/me` | Authenticated | Return current user, role grants, seller memberships, and status |
| `POST` | `/auth/refresh` | Refresh session | Rotate access/session credentials if using token refresh |
| `POST` | `/auth/forgot-password` | Public | Start password reset; return generic response to avoid account enumeration |
| `POST` | `/auth/reset-password` | Reset token | Set a new password |
| `POST` | `/auth/verify-email` | Verification token | Verify email |
| `POST` | `/auth/verify-phone` | Verification flow | Verify phone/OTP if phone login is supported |

### Signup request

```json
{
  "email": "seller@example.in",
  "phone_e164": "+919876543210",
  "password": "user-entered-secret",
  "display_name": "Meena Ravi",
  "account_type": "seller",
  "seller": {
    "display_name": "Meena’s Weaves",
    "legal_name": "Meena Ravi Textiles",
    "support_phone": "+919876543210",
    "support_email": "shop@example.in",
    "home_district_id": 3,
    "requested_plan_code": "local_free"
  }
}
```

`account_type` accepts `buyer`, `seller`, or `rider`. Seller signup should create a pending seller record and owner membership, unless the business explicitly chooses instant seller activation. Rider signup should create an application/pending partner record. Do not trust client-supplied status, commission, verification, or admin role fields. Validate email/phone uniqueness and password policy. Hash passwords using an established password-hashing scheme (Argon2id or bcrypt); never store plaintext or reversible passwords.

### Auth response

```json
{
  "user": {
    "id": "uuid",
    "display_name": "Meena Ravi",
    "email": "seller@example.in",
    "phone_e164": "+919876543210",
    "status": "pending_verification",
    "roles": ["seller"],
    "seller_memberships": [{"seller_id": "uuid", "role": "owner", "status": "active"}],
    "seller": {"id": "uuid", "display_name": "Meena’s Weaves", "status": "pending"}
  }
}
```

For cookies: set `HttpOnly`, `Secure` in HTTPS, appropriate `SameSite`, expiration, and rotation/revocation. Configure credentialed CORS for the exact Node app origins; do not combine credentialed CORS with wildcard origins. Add CSRF protection to state-changing cookie-authenticated endpoints. Never return password hashes, reset tokens, OTP secrets, or internal verification documents from `/auth/me`.

---

## 6. Districts, city selection, and delivery availability

The UI now presents all 38 Tamil Nadu districts. The database reference already defines and seeds them in `districts`; make that table the single source of truth.

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `GET` | `/districts?state_code=TN` | Public | Populate the location picker with active districts |
| `GET` | `/districts/{district_id}` | Public | District detail if needed |
| `GET` | `/delivery/availability?origin_district_id=3&destination_district_id=3&lat=...&lng=...` | Public/authenticated | Tell the UI which current delivery modes/packages are available |
| `GET` | `/delivery/quote` | Public/authenticated | Quote for cart/order items and destination; return eligible services and fees |

District response:

```json
{
  "items": [
    {"id": 3, "code": "CHENNAI", "name_en": "Chennai", "name_ta": "சென்னை", "state_code": "TN", "is_active": true}
  ]
}
```

The picker currently includes these 38 districts and expects the API to return the active set from the database: Ariyalur, Chengalpattu, Chennai, Coimbatore, Cuddalore, Dharmapuri, Dindigul, Erode, Kallakurichi, Kancheepuram, Kanniyakumari, Karur, Krishnagiri, Madurai, Mayiladuthurai, Nagapattinam, Namakkal, Nilgiris, Perambalur, Pudukkottai, Ramanathapuram, Ranipet, Salem, Sivaganga, Tenkasi, Thanjavur, Theni, Thoothukudi, Tiruchirappalli, Tirunelveli, Tirupathur, Tiruppur, Tiruvallur, Tiruvannamalai, Tiruvarur, Vellore, Viluppuram, Virudhunagar.

**Picker behavior:** persist the selected district for the visitor/account, and return it from `/auth/me` or a preference endpoint. The preview currently uses `Chennai` by default. Suggested endpoints: `GET /users/me/preferences` and `PATCH /users/me/preferences` with `shopping_district_id`. A district is not necessarily a precise city, postal code, or delivery address; use `user_addresses` for an actual delivery destination. If the product needs a separate city list, clarify whether “city” means the `delivery_locations.city` field or a new normalized `cities` table.

Availability and quote responses must be computed from active packages/rules, seller pickup locations, destination district/coordinates, order constraints, and current rider coverage. Do not infer a delivery promise solely from the selected browsing district.

---

## 7. Public discovery, makers, products, and social feed

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `GET` | `/storefront` | Public | Bootstrap payload: current user if any, active districts, categories, plans, and featured makers |
| `GET` | `/categories` | Public | Category filters |
| `GET` | `/products` | Public | Search, district/category/seller filters, sort, cursor pagination |
| `GET` | `/products/{product_id}` | Public | Product detail, active variants, seller summary, media, rating, stock/delivery summary |
| `GET` | `/sellers` | Public | Search/filter active seller profiles; optionally `district_id`, `category_id`, `q`, `sort` |
| `GET` | `/sellers/{seller_id_or_slug}` | Public | Seller storefront/profile and active catalog |
| `GET` | `/feed` | Public/authenticated | Product posts, optionally followed-only, district and category scoped |
| `GET` | `/posts/{post_id}` | Public | Post detail with product association and media |
| `POST` | `/posts/{post_id}/likes` | Authenticated | Like/unlike (or use `PUT`/`DELETE`) |
| `POST` | `/products/{product_id}/reviews` | Buyer with delivered purchase | Create a verified-purchase review |
| `GET` | `/products/{product_id}/reviews` | Public | Product reviews, cursor paginated |

Suggested product query: `GET /products?q=coffee&district_id=3&category_id=uuid&sort=popular&limit=24&cursor=...`.

Suggested product item:

```json
{
  "id": "uuid",
  "seller_id": "uuid",
  "seller": {"id": "uuid", "display_name": "Muthu’s Pantry", "slug": "muthus-pantry", "district": {"id": 14, "name_en": "Madurai"}, "is_verified": true},
  "name": "Madurai filter coffee",
  "description": "Small-batch coffee roasted in Madurai.",
  "status": "active",
  "category": {"id": "uuid", "name": "Food & pantry"},
  "variant": {"id": "uuid", "sku": "COFFEE-250", "price_paise": 32000, "compare_at_price_paise": 38000, "currency": "INR", "unit_label": "250 g", "available_quantity": 12},
  "media": [{"id": "uuid", "kind": "image", "url": "https://...", "thumbnail_url": "https://...", "alt_text": "Coffee pouch"}],
  "rating": {"average": 4.9, "count": 18},
  "created_at": "2026-10-19T10:20:30Z"
}
```

The existing schema covers `products`, `product_variants`, `product_images`, `categories`, and `reviews`, but it does **not** define creator-style social posts, follows, likes, comments, or direct messages. See [schema gaps](#schema-gaps-to-review).

---

## 8. Seller profile, plans, catalog, and inventory

### Seller workspace

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `GET` | `/seller/me` | Seller/team | Current seller profile, membership role, approval status, active plan |
| `PATCH` | `/seller/me` | Owner/manager | Update editable seller/store profile and support details |
| `GET` | `/seller/dashboard` | Seller/team | Counts, sales/order summary, low-stock items, recent messages; permission-filtered |
| `GET` | `/seller/members` | Owner/manager | Team membership |
| `POST` | `/seller/members/invitations` | Owner/manager | Invite catalog/fulfillment/finance/manager member |
| `PATCH` | `/seller/members/{user_id}` | Owner/manager | Change team role/status |
| `DELETE` | `/seller/members/{user_id}` | Owner | Revoke membership |

### Plans/subscriptions

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `GET` | `/seller-plans` | Public | Return active plans, coverage and configured fees/commission |
| `GET` | `/seller/subscription` | Seller/team | Current plan, status, effective dates, limits, commission |
| `POST` | `/seller/subscription/requests` | Seller owner | Request/upgrade plan; custom statewide plan may require review |
| `POST` | `/seller/subscription/requests/{request_id}/cancel` | Seller owner | Cancel a pending request where policy allows |
| `GET` | `/admin/seller-plans` | Admin | Plan management |
| `POST` / `PATCH` | `/admin/seller-plans[/{plan_id}]` | Admin | Configure plan catalogue, fees, commission, limits and service flags |

The four requested plan concepts are:

| UI plan concept | Coverage/service idea from product brief | Backend configuration to confirm |
| --- | --- | --- |
| Local / free | Seller serves up to 5 km; self delivery | Is 5 km radial or routed distance? Is commission actually 5%? |
| Neighbourhood | More than 5 km to a configured radius; bike partner options | Final radius, partner availability, fee and commission |
| Citywide | Entire city; possible packing service and eKart handoff | City boundary, packaging SLA/cost, eKart integration, fee/commission |
| Tamil Nadu | Inter-district statewide service; high/custom tier | Supported districts, quote rules, carrier/partner model, custom approval and pricing |

**Important:** the percentages and rupee amounts currently displayed in the preview are placeholders, not settled business policy. Prefer a `seller_plans`/`seller_subscriptions` domain model. `delivery_packages` and `delivery_package_rules` describe shipment service/pricing; they are not by themselves a seller subscription or entitlement model.

### Products and inventory

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `GET` | `/seller/products` | Seller/team catalog permission | List seller products and draft/active status |
| `POST` | `/seller/products` | Seller owner/manager/catalog | Create product and first variant; optional post/media association |
| `GET` | `/seller/products/{product_id}` | Seller/team | Edit form data |
| `PATCH` | `/seller/products/{product_id}` | Seller owner/manager/catalog | Update editable product fields |
| `DELETE` | `/seller/products/{product_id}` | Seller owner/manager/catalog | Archive/deactivate (prefer soft delete) |
| `POST` | `/seller/products/{product_id}/variants` | Seller owner/manager/catalog | Add variant/SKU/price |
| `PATCH` | `/seller/variants/{variant_id}` | Seller owner/manager/catalog | Update price/attributes/status |
| `PUT` | `/seller/variants/{variant_id}/inventory` | Seller owner/manager/catalog | Set stock via an audited adjustment |
| `GET` | `/seller/inventory?low_stock=true` | Seller/team | Inventory summary |

Product creation should validate owner seller ID from the authenticated membership, category, price (paise), SKU uniqueness, inventory and plan limits. Never trust a submitted `seller_id`, commission rate, rating, verification flag, or stock reservation. Product media should be uploaded through the media flow before linking its media ID.

Example:

```json
{
  "name": "Madurai filter coffee",
  "description": "Small-batch coffee roasted in Madurai.",
  "category_id": "uuid",
  "status": "draft",
  "variants": [{"sku": "COFFEE-250", "price_paise": 32000, "compare_at_price_paise": 38000, "currency": "INR", "unit_label": "250 g", "quantity_on_hand": 12}],
  "media_ids": ["uuid"]
}
```

---

## 9. Media upload for product photos and videos

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `POST` | `/media/upload-intents` | Authenticated seller/team | Request upload authorization for an image/video |
| `POST` | `/media/{media_id}/complete` | Same uploader | Confirm upload and run/finish processing |
| `GET` | `/media/{media_id}` | Public if attached to active product; otherwise owner | Read media metadata/status |
| `DELETE` | `/media/{media_id}` | Owner/team with catalog permission | Remove unreferenced media |

Example upload intent:

```json
{
  "file_name": "coffee-making.mp4",
  "content_type": "video/mp4",
  "size_bytes": 18200000,
  "kind": "video",
  "alt_text": "Coffee being prepared"
}
```

Return `media_id`, a short-lived `upload_url` or multipart instructions, required headers, expiry, and a `complete` endpoint. Enforce MIME/extension/size/duration limits; inspect actual file signatures; scan uploads; transcode/thumbnail videos; store original and derived media outside the API process. Return stable CDN URLs only after the asset is ready. The preview currently accepts media URLs; production should upload files rather than trusting arbitrary user-provided URLs.

---

## 10. Follows, saved products, feed, and seller messages

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `GET` | `/users/me/follows` | Authenticated | Following list |
| `PUT` | `/users/me/follows/{seller_id}` | Authenticated | Follow seller (idempotent) |
| `DELETE` | `/users/me/follows/{seller_id}` | Authenticated | Unfollow seller |
| `GET` | `/users/me/saved-products` | Authenticated | Saved list |
| `PUT` | `/users/me/saved-products/{product_id}` | Authenticated | Save product (idempotent) |
| `DELETE` | `/users/me/saved-products/{product_id}` | Authenticated | Unsave product |
| `GET` | `/conversations` | Authenticated | Current user's inbox, last-message preview, unread count |
| `POST` | `/conversations` | Authenticated | Start/retrieve conversation with seller |
| `GET` | `/conversations/{conversation_id}/messages` | Participant | Cursor-paginated messages |
| `POST` | `/conversations/{conversation_id}/messages` | Participant | Send text/media message |
| `POST` | `/conversations/{conversation_id}/read` | Participant | Mark messages read |

Example message:

```json
{
  "id": "uuid",
  "conversation_id": "uuid",
  "sender": {"id": "uuid", "display_name": "Asha"},
  "body": "Is this available in a smaller size?",
  "media": [],
  "created_at": "2026-10-19T10:20:30Z",
  "read_at": null
}
```

Only conversation participants may read/send. Add user blocking/reporting, rate limits, anti-spam controls, and moderation/admin access auditing. For v1, REST polling is sufficient; document a WebSocket or SSE endpoint later if live chat is required. Do not expose private phone/email until a specific business flow permits it.

---

## 11. Cart, checkout, orders, payments, refunds, reviews

The current preview bag is browser-local and does not check out. These routes make it a real cart and order flow.

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `GET` | `/cart` | Guest token or buyer | Get cart, current item prices, seller grouping, totals |
| `POST` | `/cart/items` | Guest token or buyer | Add variant and quantity |
| `PATCH` | `/cart/items/{item_id}` | Cart owner | Change quantity |
| `DELETE` | `/cart/items/{item_id}` | Cart owner | Remove item |
| `POST` | `/checkout/quote` | Guest token or buyer | Revalidate stock/address/coupon; compute delivery/tax/total and quote expiry |
| `POST` | `/orders` | Authenticated buyer, or guest if enabled | Place order; require `Idempotency-Key` header |
| `GET` | `/orders` | Buyer | List own orders; seller/rider views use separate seller/delivery endpoints |
| `GET` | `/orders/{order_id}` | Buyer who owns it | Details and status timeline |
| `POST` | `/orders/{order_id}/cancel` | Buyer if policy allows | Request cancel; return new state |
| `POST` | `/payments/{payment_id}/verify` | Buyer/verified payment callback | Verify provider transaction; provider webhooks are server-to-server |
| `POST` | `/payments/webhooks/{provider}` | Provider signature | Payment status callback, signature checked |
| `POST` | `/orders/{order_id}/refund-requests` | Buyer | Request return/refund where eligible |
| `POST` | `/products/{product_id}/reviews` | Buyer with delivered order item | Verified review |

Order creation must recalculate all totals on the server, reserve inventory transactionally, snapshot prices/address, enforce one idempotent result per key, and create delivery records as appropriate. Never treat a client quote or payment success screen as proof of payment. The existing schema has `carts`, `cart_items`, `orders`, `order_items`, `payments`, `shipments`, `refunds`, `coupons`, and `idempotency_keys` to support most of this flow.

---

## 12. Seller order fulfilment and delivery partners

### Seller fulfilment

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `GET` | `/seller/orders?status=confirmed` | Seller/team fulfillment | Seller's order lines and fulfilment tasks only |
| `GET` | `/seller/orders/{order_id}` | Seller/team fulfillment | Seller-scoped order detail |
| `POST` | `/seller/orders/{order_id}/accept` | Seller/team fulfillment | Accept/prepare order |
| `POST` | `/seller/orders/{order_id}/reject` | Seller owner/manager/fulfillment | Reject with reason/policy |
| `POST` | `/seller/orders/{order_id}/ready-for-pickup` | Seller/team fulfillment | Mark package ready |
| `POST` | `/seller/locations` | Seller owner/manager | Create pickup/store location |
| `PATCH` | `/seller/locations/{location_id}` | Seller owner/manager | Update own pickup location |
| `GET` | `/seller/payouts` | Owner/finance | Payout ledger/status |

### Rider onboarding and deliveries

| Method | Endpoint | Access | Use |
| --- | --- | --- | --- |
| `GET` | `/rider/me` | Rider | Profile, verification, status, service areas |
| `PATCH` | `/rider/me` | Rider | Update allowed contact/vehicle/profile fields |
| `PUT` | `/rider/service-areas` | Rider, pending or active as policy allows | Set home district and chosen service area requests |
| `POST` | `/rider/applications` | Authenticated rider | Submit/complete onboarding details |
| `GET` | `/rider/deliveries?status=offered` | Active rider | Offers assigned to this rider |
| `POST` | `/rider/deliveries/{delivery_id}/accept` | Assigned rider | Accept offer |
| `POST` | `/rider/deliveries/{delivery_id}/reject` | Assigned rider | Reject offer with optional reason |
| `POST` | `/rider/deliveries/{delivery_id}/status` | Assigned rider | Pickup/in-transit/delivered/failed event |
| `GET` | `/rider/deliveries/{delivery_id}` | Assigned rider | Necessary delivery info only |
| `GET` | `/seller/deliveries/{delivery_id}` | Seller/team fulfillment | Seller-visible delivery status |
| `GET` | `/orders/{order_id}/tracking` | Buyer owner | Customer-safe delivery timeline |

The current schema includes `delivery_partners`, service areas, packages/rules, `deliveries`, assignments, status events, and quotes. Use a state machine and append-only status events. A rider must not set arbitrary delivery statuses or update another rider's delivery. Only expose the recipient's necessary address/contact details after assignment and according to operational policy.

---

## 13. Admin/operations endpoints

These are role-protected and should be implemented only as operational needs are confirmed.

| Method | Endpoint | Use |
| --- | --- | --- |
| `GET` | `/admin/sellers?status=pending` | Review seller applications |
| `POST` | `/admin/sellers/{seller_id}/approve` | Approve seller, optionally assign commission/plan |
| `POST` | `/admin/sellers/{seller_id}/reject` | Reject with recorded reason |
| `PATCH` | `/admin/sellers/{seller_id}/status` | Pause/suspend/reactivate with audit record |
| `GET` | `/admin/riders?status=pending_verification` | Review rider applications |
| `POST` | `/admin/riders/{rider_id}/verify` | Verify/activate rider |
| `PATCH` | `/admin/riders/{rider_id}/status` | Pause/suspend/reactivate rider |
| `GET` | `/admin/delivery-packages` | Inspect delivery package/rules |
| `POST` / `PATCH` | `/admin/delivery-packages[/{id}]` | Configure package and rules |
| `GET` | `/admin/orders` | Operational order lookup with strict audit/access control |
| `GET` | `/admin/reports/summary` | Aggregated operations metrics |
| `GET` | `/admin/audit-logs` | Audit trail; restrict and redact sensitive fields |

Use the existing `audit_logs` for sensitive/admin changes, membership and role changes, seller/rider status, plan/commission changes, refunds, and manual inventory adjustments. Keep sensitive access reviewable.

---

## 14. Schema gaps to review

The database reference is strong for users, addresses, seller teams, catalog, inventory, cart/orders/payments, reviews, payouts, audit/idempotency, districts, and delivery. The UI also requires social features that are not represented in the listed tables.

| Gap | Proposed model/API support |
| --- | --- |
| Global roles | Add `user_roles`/`roles` or a constrained `users.role` plus permission policy. `seller_members.role` is a seller-scoped role, not the global buyer/seller/rider/admin account role. A normalized role-grant table is more extensible. |
| Social product/video posts | Add `seller_posts` (seller/user, caption, status, created_at), `post_media`, and optional `post_products` relation. Products may appear in feed independently of a post. |
| Follow sellers | Add `seller_follows(user_id, seller_id, created_at)` with unique pair and indexes. |
| Saved products | Add `saved_products(user_id, product_id, created_at)` with unique pair. |
| Likes/comments/reports | Add post/product reaction and comment/report tables if these are in scope; define moderation and deletion behavior. |
| Messaging | Add `conversations`, `conversation_participants`, `messages`, optional `message_media`, `message_reads`, and `user_blocks`. Store only necessary content and enforce participant authorization. |
| Seller plans/subscriptions | Add `seller_plans` and `seller_subscriptions` or equivalent versioned configuration, effective dates/status, commission basis points, radius/district coverage and entitlements. Keep shipment `delivery_packages` distinct. |
| Shopping district preference | Add `users.shopping_district_id` or a `user_preferences` table referencing `districts`. Could alternatively store in client only, but server persistence is needed across devices. |
| Media asset lifecycle | Add `media_assets` with owner, storage key, content type, size, kind, processing/moderation state, thumbnail, and references/cleanup lifecycle. Existing `product_images` may point to `object_key`; videos and social post media need broader support. |
| Rider application/profile | `delivery_partners` has status, vehicle/mode, and home district; confirm fields for identity/onboarding documents, contact, emergency contact, verification metadata, and retention policy. Store private documents separately with strict access controls. |
| City normalization | The schema has `delivery_locations.city` as text and districts as normalized rows. Decide if distinct city/area/postal-code search needs separate tables or address-level city text is enough. |

Please call out if you prefer to defer follows, saved items, chat, media posts, plans, or rider onboarding from the first API milestone.

---

## 15. Frontend bootstrap and current integration

### Recommended bootstrap

`GET /api/v1/storefront?district_id=3` should return a compact public payload, for example:

```json
{
  "user": null,
  "selected_district": {"id": 3, "code": "CHENNAI", "name_en": "Chennai", "name_ta": "சென்னை"},
  "districts": [{"id": 3, "code": "CHENNAI", "name_en": "Chennai", "name_ta": "சென்னை"}],
  "categories": [],
  "seller_plans": [],
  "featured_sellers": [],
  "feed": {"items": [], "next_cursor": null}
}
```

The server response can include a minimal current-user summary only when authenticated. Public bootstrap should not expose private profile, inventory, phone, or order data.

### Current frontend integration

`app.js` currently uses these placeholder calls only when `API_BASE_URL` is configured:

| Current call | Needed contract |
| --- | --- |
| `POST /auth/signup` | Signup request/response and cookie/session semantics |
| `POST /auth/login` | Login request/response; UI expects `response.user` or a user object |
| `POST /products` | Seller product/post creation; should evolve to media upload then `/seller/products` |
| `POST /messages` | Current UI sends `{ "sellerId": "...", "text": "..." }`; recommend conversation endpoints in section 9 |
| `PATCH /profile` | Current UI sends profile fields; recommend `/users/me` for buyer profile and `/seller/me` for seller storefront fields |

`API_BASE_URL` is injected by the Node app at `/runtime-config.js`. The backend should confirm the canonical path prefix, CORS/cookie config, and DTO shapes. Until the contract is fixed, treat those calls as stubs; do not build business rules around their current payloads.

---

## 16. Suggested implementation milestones

### Milestone 1 — account and browse foundation

1. `/auth/signup`, `/auth/login`, `/auth/logout`, `/auth/me`.
2. `/districts`, saved shopping district preference.
3. `/storefront`, `/categories`, `/products`, `/products/{id}`, seller public profile.
4. Seller application/status and plan catalogue; seller profile.
5. Product create/edit and image upload.

### Milestone 2 — social and seller operations

1. Follow and saved-product routes.
2. Posts and image/video media processing.
3. Conversations/messages.
4. Seller dashboard, inventory, orders and fulfilment.

### Milestone 3 — transactional marketplace

1. Cart and checkout quote.
2. Delivery quote and rider coverage.
3. Order placement, payment callbacks, refunds, verified reviews.
4. Rider onboarding, assignment, tracking, and operational admin routes.

This ordering lets the UI connect district selection and discovery early while the payment and delivery policies are being finalized.

---

## 17. Acceptance checks for API review

- [ ] OpenAPI exposes every agreed endpoint, models, enums, auth requirements, and error response.
- [ ] The API returns all active Tamil Nadu districts from the database, with stable IDs and English/Tamil labels.
- [ ] Signup cannot grant `admin` or seller approval status from client input.
- [ ] Seller team membership permissions are checked for every seller resource.
- [ ] Seller/rider pending or suspended states are enforced, not just shown in the UI.
- [ ] Public catalog never reveals private buyer data or seller-only draft/inventory fields.
- [ ] Image and video uploads enforce type/size and processing status.
- [ ] Feed and chat access checks enforce privacy and ownership.
- [ ] Plan/commission/delivery rules are server-configured and versioned; frontend values are not authoritative.
- [ ] Order totals, inventory reservations, quote expiry, payment verification, and idempotency are server-side.
- [ ] Delivery assignment/status transitions are authorized and audited.
- [ ] API returns consistent errors, request IDs, pagination cursors, and UTC timestamps.
- [ ] CORS, cookies/CSRF or token storage, rate limits, secrets, and upload access are configured for the deployed origins.
- [ ] API base URL, database password, and dedicated application encryption key are supplied independently through deployment configuration and never committed to source control.

