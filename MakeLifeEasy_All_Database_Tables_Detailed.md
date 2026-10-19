# MakeLifeEasy --- Complete PostgreSQL Table Structures

> **Connection and secret handling:** PostgreSQL is the application database. Supply host, port, database name, username, and `DATABASE_PASSWORD` independently through protected deployment configuration; do not add a database-password column to this schema. The `users.password_hash` field below stores one-way hashes of end-user login passwords (Argon2id or bcrypt), not encrypted passwords or the PostgreSQL credential. `APP_ENCRYPTION_KEY` is a separate runtime secret reserved only for explicitly selected application data-field encryption. See [Environment and deployment handoff](./ProductStore_Python_Environment_Deployment_Handoff.md) for the full configuration and key-handling contract.

## `users`

  ---------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- ---------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  email                   CITEXT                  NULL, UNIQUE

  phone_e164              VARCHAR(16)             NULL, UNIQUE

  password_hash           TEXT                    NULL

  display_name            VARCHAR(120)            NOT NULL

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'pending_verification'`,
                                                  CHECK IN (`'active'`,
                                                  `'suspended'`,
                                                  `'pending_verification'`,
                                                  `'closed'`)

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  ---------------------------------------------------------------------------

``` sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email CITEXT UNIQUE,
  phone_e164 VARCHAR(16) UNIQUE,
  password_hash TEXT,
  display_name VARCHAR(120) NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending_verification'
    CHECK (status IN ('active','suspended','pending_verification','closed')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (email IS NOT NULL OR phone_e164 IS NOT NULL)
);
```

## `user_addresses`

  Column           PostgreSQL type   Constraints
  ---------------- ----------------- ----------------------------------------------
  id               UUID              PRIMARY KEY, DEFAULT `gen_random_uuid()`
  user_id          UUID              NOT NULL, FK → `users(id)` ON DELETE CASCADE
  recipient_name   VARCHAR(120)      NOT NULL
  phone_e164       VARCHAR(16)       NOT NULL
  address_line1    TEXT              NOT NULL
  address_line2    TEXT              NULL
  landmark         TEXT              NULL
  city             VARCHAR(120)      NOT NULL
  district         VARCHAR(120)      NOT NULL
  state_code       VARCHAR(10)       NOT NULL, DEFAULT `'TN'`
  postal_code      VARCHAR(10)       NOT NULL
  country_code     CHAR(2)           NOT NULL, DEFAULT `'IN'`
  latitude         NUMERIC(9,6)      NULL, CHECK -90..90
  longitude        NUMERIC(9,6)      NULL, CHECK -180..180
  is_default       BOOLEAN           NOT NULL, DEFAULT FALSE
  created_at       TIMESTAMPTZ       NOT NULL, DEFAULT `now()`
  updated_at       TIMESTAMPTZ       NOT NULL, DEFAULT `now()`

``` sql
CREATE TABLE user_addresses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  recipient_name VARCHAR(120) NOT NULL,
  phone_e164 VARCHAR(16) NOT NULL,
  address_line1 TEXT NOT NULL,
  address_line2 TEXT,
  landmark TEXT,
  city VARCHAR(120) NOT NULL,
  district VARCHAR(120) NOT NULL,
  state_code VARCHAR(10) NOT NULL DEFAULT 'TN',
  postal_code VARCHAR(10) NOT NULL,
  country_code CHAR(2) NOT NULL DEFAULT 'IN',
  latitude NUMERIC(9,6) CHECK (latitude BETWEEN -90 AND 90),
  longitude NUMERIC(9,6) CHECK (longitude BETWEEN -180 AND 180),
  is_default BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_user_addresses_user ON user_addresses(user_id);
CREATE UNIQUE INDEX uq_user_default_address ON user_addresses(user_id) WHERE is_default;
```

## `sellers`

  --------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- --------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  legal_name              VARCHAR(200)            NOT NULL

  display_name            VARCHAR(160)            NOT NULL

  slug                    VARCHAR(180)            NOT NULL, UNIQUE

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'pending'`, CHECK IN
                                                  (`'pending'`, `'active'`,
                                                  `'paused'`, `'rejected'`,
                                                  `'suspended'`)

  support_phone           VARCHAR(16)             NULL

  support_email           CITEXT                  NULL

  pickup_address_id       UUID                    NULL, FK →
                                                  `delivery_locations(id)`
                                                  added after delivery table
                                                  exists

  commission_bps          INTEGER                 NOT NULL, DEFAULT 0, CHECK
                                                  0..10000

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  --------------------------------------------------------------------------

``` sql
CREATE TABLE sellers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  legal_name VARCHAR(200) NOT NULL,
  display_name VARCHAR(160) NOT NULL,
  slug VARCHAR(180) NOT NULL UNIQUE,
  status TEXT NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending','active','paused','rejected','suspended')),
  support_phone VARCHAR(16),
  support_email CITEXT,
  pickup_address_id UUID,
  commission_bps INTEGER NOT NULL DEFAULT 0 CHECK (commission_bps BETWEEN 0 AND 10000),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## `seller_members`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  seller_id               UUID                    NOT NULL, FK →
                                                  `sellers(id)` ON DELETE
                                                  CASCADE

  user_id                 UUID                    NOT NULL, FK →
                                                  `users(id)` ON DELETE
                                                  CASCADE

  role                    TEXT                    NOT NULL, CHECK IN
                                                  (`'owner'`,
                                                  `'manager'`,
                                                  `'catalog'`,
                                                  `'fulfillment'`,
                                                  `'finance'`)

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'active'`, CHECK IN
                                                  (`'active'`,
                                                  `'revoked'`)

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  -----------------------------------------------------------------------

``` sql
CREATE TABLE seller_members (
  seller_id UUID NOT NULL REFERENCES sellers(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('owner','manager','catalog','fulfillment','finance')),
  status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','revoked')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (seller_id, user_id)
);
CREATE INDEX idx_seller_members_user ON seller_members(user_id);
```

## `categories`

  Column        PostgreSQL type   Constraints
  ------------- ----------------- ------------------------------------------------
  id            UUID              PRIMARY KEY, DEFAULT `gen_random_uuid()`
  parent_id     UUID              NULL, FK → `categories(id)` ON DELETE SET NULL
  name          VARCHAR(120)      NOT NULL
  slug          VARCHAR(160)      NOT NULL, UNIQUE
  description   TEXT              NULL
  is_active     BOOLEAN           NOT NULL, DEFAULT TRUE
  sort_order    INTEGER           NOT NULL, DEFAULT 0
  created_at    TIMESTAMPTZ       NOT NULL, DEFAULT `now()`
  updated_at    TIMESTAMPTZ       NOT NULL, DEFAULT `now()`

``` sql
CREATE TABLE categories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  parent_id UUID REFERENCES categories(id) ON DELETE SET NULL,
  name VARCHAR(120) NOT NULL,
  slug VARCHAR(160) NOT NULL UNIQUE,
  description TEXT,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  sort_order INTEGER NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_categories_parent_active ON categories(parent_id, is_active, sort_order);
```

## `products`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  seller_id               UUID                    NOT NULL, FK →
                                                  `sellers(id)`

  name                    VARCHAR(240)            NOT NULL

  slug                    VARCHAR(260)            NOT NULL

  description             TEXT                    NULL

  brand                   VARCHAR(120)            NULL

  tax_code                VARCHAR(40)             NULL

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'draft'`, CHECK IN
                                                  (`'draft'`, `'active'`,
                                                  `'paused'`,
                                                  `'archived'`)

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  -----------------------------------------------------------------------

``` sql
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  seller_id UUID NOT NULL REFERENCES sellers(id) ON DELETE RESTRICT,
  name VARCHAR(240) NOT NULL,
  slug VARCHAR(260) NOT NULL,
  description TEXT,
  brand VARCHAR(120),
  tax_code VARCHAR(40),
  status TEXT NOT NULL DEFAULT 'draft'
    CHECK (status IN ('draft','active','paused','archived')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (seller_id, slug)
);
CREATE INDEX idx_products_seller_status ON products(seller_id, status);
CREATE INDEX idx_products_status_created ON products(status, created_at DESC);
```

## `product_categories`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  product_id              UUID                    NOT NULL, FK →
                                                  `products(id)` ON
                                                  DELETE CASCADE

  category_id             UUID                    NOT NULL, FK →
                                                  `categories(id)` ON
                                                  DELETE RESTRICT

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  -----------------------------------------------------------------------

``` sql
CREATE TABLE product_categories (
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  category_id UUID NOT NULL REFERENCES categories(id) ON DELETE RESTRICT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (product_id, category_id)
);
CREATE INDEX idx_product_categories_category ON product_categories(category_id, product_id);
```

## `product_variants`

  Column                   PostgreSQL type   Constraints
  ------------------------ ----------------- -------------------------------------------------
  id                       UUID              PRIMARY KEY, DEFAULT `gen_random_uuid()`
  product_id               UUID              NOT NULL, FK → `products(id)` ON DELETE CASCADE
  sku                      VARCHAR(100)      NOT NULL, UNIQUE
  option_values            JSONB             NOT NULL, DEFAULT `'{}'`
  price_paise              BIGINT            NOT NULL, CHECK \>= 0
  compare_at_price_paise   BIGINT            NULL, CHECK \>= 0
  currency                 CHAR(3)           NOT NULL, DEFAULT `'INR'`
  weight_grams             INTEGER           NULL, CHECK \>= 0
  is_active                BOOLEAN           NOT NULL, DEFAULT TRUE
  created_at               TIMESTAMPTZ       NOT NULL, DEFAULT `now()`
  updated_at               TIMESTAMPTZ       NOT NULL, DEFAULT `now()`

``` sql
CREATE TABLE product_variants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  sku VARCHAR(100) NOT NULL UNIQUE,
  option_values JSONB NOT NULL DEFAULT '{}'::jsonb,
  price_paise BIGINT NOT NULL CHECK (price_paise >= 0),
  compare_at_price_paise BIGINT CHECK (compare_at_price_paise >= 0),
  currency CHAR(3) NOT NULL DEFAULT 'INR',
  weight_grams INTEGER CHECK (weight_grams >= 0),
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_variants_product_active ON product_variants(product_id, is_active);
```

## `product_images`

  ------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- ------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  product_id              UUID                    NOT NULL, FK →
                                                  `products(id)` ON DELETE
                                                  CASCADE

  variant_id              UUID                    NULL, FK →
                                                  `product_variants(id)`
                                                  ON DELETE CASCADE

  object_key              TEXT                    NOT NULL

  image_url               TEXT                    NULL

  alt_text                VARCHAR(240)            NULL

  sort_order              INTEGER                 NOT NULL, DEFAULT 0

  is_primary              BOOLEAN                 NOT NULL, DEFAULT FALSE

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  ------------------------------------------------------------------------

``` sql
CREATE TABLE product_images (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  variant_id UUID REFERENCES product_variants(id) ON DELETE CASCADE,
  object_key TEXT NOT NULL,
  image_url TEXT,
  alt_text VARCHAR(240),
  sort_order INTEGER NOT NULL DEFAULT 0,
  is_primary BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_product_images_gallery ON product_images(product_id, sort_order);
CREATE UNIQUE INDEX uq_product_primary_image ON product_images(product_id) WHERE is_primary AND variant_id IS NULL;
```

## `inventory`

  --------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- --------------------------
  variant_id              UUID                    NOT NULL, FK →
                                                  `product_variants(id)` ON
                                                  DELETE RESTRICT

  location_id             UUID                    NOT NULL, FK →
                                                  `delivery_locations(id)`
                                                  ON DELETE RESTRICT

  quantity_on_hand        INTEGER                 NOT NULL, DEFAULT 0, CHECK
                                                  \>= 0

  quantity_reserved       INTEGER                 NOT NULL, DEFAULT 0, CHECK
                                                  \>= 0 AND \<=
                                                  quantity_on_hand

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  --------------------------------------------------------------------------

``` sql
CREATE TABLE inventory (
  variant_id UUID NOT NULL REFERENCES product_variants(id) ON DELETE RESTRICT,
  location_id UUID NOT NULL REFERENCES delivery_locations(id) ON DELETE RESTRICT,
  quantity_on_hand INTEGER NOT NULL DEFAULT 0 CHECK (quantity_on_hand >= 0),
  quantity_reserved INTEGER NOT NULL DEFAULT 0 CHECK (quantity_reserved >= 0 AND quantity_reserved <= quantity_on_hand),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (variant_id, location_id)
);
```

## `inventory_movements`

  --------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- --------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  variant_id              UUID                    NOT NULL, FK →
                                                  `product_variants(id)`

  location_id             UUID                    NOT NULL, FK →
                                                  `delivery_locations(id)`

  movement_type           TEXT                    NOT NULL, CHECK IN
                                                  (`'receipt'`,
                                                  `'reservation'`,
                                                  `'release'`, `'dispatch'`,
                                                  `'return'`,
                                                  `'adjustment'`)

  quantity_delta          INTEGER                 NOT NULL, CHECK \<\> 0

  reference_type          TEXT                    NULL

  reference_id            UUID                    NULL

  created_by              UUID                    NULL, FK → `users(id)` ON
                                                  DELETE SET NULL

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  notes                   TEXT                    NULL
  --------------------------------------------------------------------------

``` sql
CREATE TABLE inventory_movements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  variant_id UUID NOT NULL REFERENCES product_variants(id) ON DELETE RESTRICT,
  location_id UUID NOT NULL REFERENCES delivery_locations(id) ON DELETE RESTRICT,
  movement_type TEXT NOT NULL CHECK (movement_type IN ('receipt','reservation','release','dispatch','return','adjustment')),
  quantity_delta INTEGER NOT NULL CHECK (quantity_delta <> 0),
  reference_type TEXT,
  reference_id UUID,
  created_by UUID REFERENCES users(id) ON DELETE SET NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  notes TEXT
);
CREATE INDEX idx_inventory_movements_stock_time ON inventory_movements(variant_id, location_id, created_at DESC);
CREATE INDEX idx_inventory_movements_reference ON inventory_movements(reference_type, reference_id);
```

## `carts`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  user_id                 UUID                    NULL, FK → `users(id)`
                                                  ON DELETE CASCADE

  guest_token_hash        TEXT                    NULL, UNIQUE

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'active'`, CHECK IN
                                                  (`'active'`,
                                                  `'converted'`,
                                                  `'abandoned'`,
                                                  `'expired'`)

  currency                CHAR(3)                 NOT NULL, DEFAULT
                                                  `'INR'`

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`

  expires_at              TIMESTAMPTZ             NULL
  -----------------------------------------------------------------------

``` sql
CREATE TABLE carts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  guest_token_hash TEXT UNIQUE,
  status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','converted','abandoned','expired')),
  currency CHAR(3) NOT NULL DEFAULT 'INR',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at TIMESTAMPTZ,
  CHECK (user_id IS NOT NULL OR guest_token_hash IS NOT NULL)
);
CREATE UNIQUE INDEX uq_one_active_cart_per_user ON carts(user_id) WHERE user_id IS NOT NULL AND status = 'active';
```

## `cart_items`

  ------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- ------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  cart_id                 UUID                    NOT NULL, FK →
                                                  `carts(id)` ON DELETE
                                                  CASCADE

  variant_id              UUID                    NOT NULL, FK →
                                                  `product_variants(id)`
                                                  ON DELETE RESTRICT

  quantity                INTEGER                 NOT NULL, CHECK \> 0

  added_at                TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  ------------------------------------------------------------------------

``` sql
CREATE TABLE cart_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  cart_id UUID NOT NULL REFERENCES carts(id) ON DELETE CASCADE,
  variant_id UUID NOT NULL REFERENCES product_variants(id) ON DELETE RESTRICT,
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  added_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (cart_id, variant_id)
);
CREATE INDEX idx_cart_items_variant ON cart_items(variant_id);
```

## `orders`

  -----------------------------------------------------------------------------
  Column                      PostgreSQL type         Constraints
  --------------------------- ----------------------- -------------------------
  id                          UUID                    PRIMARY KEY, DEFAULT
                                                      `gen_random_uuid()`

  order_number                VARCHAR(40)             NOT NULL, UNIQUE

  user_id                     UUID                    NOT NULL, FK →
                                                      `users(id)` ON DELETE
                                                      RESTRICT

  status                      TEXT                    NOT NULL, DEFAULT
                                                      `'pending_payment'`,
                                                      CHECK IN
                                                      (`'pending_payment'`,
                                                      `'confirmed'`,
                                                      `'processing'`,
                                                      `'shipped'`,
                                                      `'delivered'`,
                                                      `'cancelled'`,
                                                      `'partially_refunded'`,
                                                      `'refunded'`)

  currency                    CHAR(3)                 NOT NULL, DEFAULT `'INR'`

  subtotal_paise              BIGINT                  NOT NULL, CHECK \>= 0

  discount_paise              BIGINT                  NOT NULL, DEFAULT 0,
                                                      CHECK \>= 0

  delivery_fee_paise          BIGINT                  NOT NULL, DEFAULT 0,
                                                      CHECK \>= 0

  tax_paise                   BIGINT                  NOT NULL, DEFAULT 0,
                                                      CHECK \>= 0

  total_paise                 BIGINT                  NOT NULL, CHECK \>= 0

  shipping_address_snapshot   JSONB                   NOT NULL

  billing_address_snapshot    JSONB                   NULL

  coupon_id                   UUID                    NULL, FK → `coupons(id)`
                                                      added after coupons table
                                                      exists

  idempotency_key             TEXT                    NULL, UNIQUE

  placed_at                   TIMESTAMPTZ             NULL

  created_at                  TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  updated_at                  TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  -----------------------------------------------------------------------------

``` sql
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_number VARCHAR(40) NOT NULL UNIQUE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  status TEXT NOT NULL DEFAULT 'pending_payment'
    CHECK (status IN ('pending_payment','confirmed','processing','shipped','delivered','cancelled','partially_refunded','refunded')),
  currency CHAR(3) NOT NULL DEFAULT 'INR',
  subtotal_paise BIGINT NOT NULL CHECK (subtotal_paise >= 0),
  discount_paise BIGINT NOT NULL DEFAULT 0 CHECK (discount_paise >= 0),
  delivery_fee_paise BIGINT NOT NULL DEFAULT 0 CHECK (delivery_fee_paise >= 0),
  tax_paise BIGINT NOT NULL DEFAULT 0 CHECK (tax_paise >= 0),
  total_paise BIGINT NOT NULL CHECK (total_paise >= 0),
  shipping_address_snapshot JSONB NOT NULL,
  billing_address_snapshot JSONB,
  coupon_id UUID,
  idempotency_key TEXT UNIQUE,
  placed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);
```

## `order_items`

  ------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- ------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  order_id                UUID                    NOT NULL, FK →
                                                  `orders(id)` ON DELETE
                                                  RESTRICT

  seller_id               UUID                    NOT NULL, FK →
                                                  `sellers(id)` ON DELETE
                                                  RESTRICT

  product_id              UUID                    NULL, FK →
                                                  `products(id)` ON DELETE
                                                  SET NULL

  variant_id              UUID                    NULL, FK →
                                                  `product_variants(id)`
                                                  ON DELETE SET NULL

  sku_snapshot            VARCHAR(100)            NOT NULL

  product_name_snapshot   VARCHAR(240)            NOT NULL

  options_snapshot        JSONB                   NOT NULL, DEFAULT `'{}'`

  unit_price_paise        BIGINT                  NOT NULL, CHECK \>= 0

  quantity                INTEGER                 NOT NULL, CHECK \> 0

  tax_paise               BIGINT                  NOT NULL, DEFAULT 0,
                                                  CHECK \>= 0

  discount_paise          BIGINT                  NOT NULL, DEFAULT 0,
                                                  CHECK \>= 0

  line_total_paise        BIGINT                  NOT NULL, CHECK \>= 0

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  ------------------------------------------------------------------------

``` sql
CREATE TABLE order_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID NOT NULL REFERENCES orders(id) ON DELETE RESTRICT,
  seller_id UUID NOT NULL REFERENCES sellers(id) ON DELETE RESTRICT,
  product_id UUID REFERENCES products(id) ON DELETE SET NULL,
  variant_id UUID REFERENCES product_variants(id) ON DELETE SET NULL,
  sku_snapshot VARCHAR(100) NOT NULL,
  product_name_snapshot VARCHAR(240) NOT NULL,
  options_snapshot JSONB NOT NULL DEFAULT '{}'::jsonb,
  unit_price_paise BIGINT NOT NULL CHECK (unit_price_paise >= 0),
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  tax_paise BIGINT NOT NULL DEFAULT 0 CHECK (tax_paise >= 0),
  discount_paise BIGINT NOT NULL DEFAULT 0 CHECK (discount_paise >= 0),
  line_total_paise BIGINT NOT NULL CHECK (line_total_paise >= 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_order_items_order ON order_items(order_id);
CREATE INDEX idx_order_items_seller ON order_items(seller_id, created_at DESC);
```

## `payments`

  -------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  order_id                UUID                    NOT NULL, FK →
                                                  `orders(id)` ON DELETE
                                                  RESTRICT

  provider                VARCHAR(60)             NOT NULL

  provider_payment_id     TEXT                    NULL

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'created'`, CHECK IN
                                                  (`'created'`,
                                                  `'pending'`,
                                                  `'authorized'`,
                                                  `'captured'`, `'failed'`,
                                                  `'cancelled'`,
                                                  `'refunded'`,
                                                  `'partially_refunded'`)

  amount_paise            BIGINT                  NOT NULL, CHECK \>= 0

  currency                CHAR(3)                 NOT NULL, DEFAULT `'INR'`

  idempotency_key         TEXT                    NOT NULL, UNIQUE

  provider_order_id       TEXT                    NULL

  gateway_response        JSONB                   NULL

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  -------------------------------------------------------------------------

``` sql
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID NOT NULL REFERENCES orders(id) ON DELETE RESTRICT,
  provider VARCHAR(60) NOT NULL,
  provider_payment_id TEXT,
  status TEXT NOT NULL DEFAULT 'created'
    CHECK (status IN ('created','pending','authorized','captured','failed','cancelled','refunded','partially_refunded')),
  amount_paise BIGINT NOT NULL CHECK (amount_paise >= 0),
  currency CHAR(3) NOT NULL DEFAULT 'INR',
  idempotency_key TEXT NOT NULL UNIQUE,
  provider_order_id TEXT,
  gateway_response JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX uq_payment_provider_reference ON payments(provider, provider_payment_id) WHERE provider_payment_id IS NOT NULL;
CREATE INDEX idx_payments_order_created ON payments(order_id, created_at DESC);
```

## `shipments`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  order_id                UUID                    NOT NULL, FK →
                                                  `orders(id)` ON DELETE
                                                  RESTRICT

  carrier                 VARCHAR(120)            NULL

  tracking_number         VARCHAR(160)            NULL

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'pending'`, CHECK IN
                                                  (`'pending'`,
                                                  `'assigned'`,
                                                  `'picked_up'`,
                                                  `'in_transit'`,
                                                  `'delivered'`,
                                                  `'failed'`,
                                                  `'returned'`,
                                                  `'cancelled'`)

  delivery_fee_paise      BIGINT                  NOT NULL, DEFAULT 0,
                                                  CHECK \>= 0

  shipped_at              TIMESTAMPTZ             NULL

  delivered_at            TIMESTAMPTZ             NULL

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  -----------------------------------------------------------------------

``` sql
CREATE TABLE shipments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID NOT NULL REFERENCES orders(id) ON DELETE RESTRICT,
  carrier VARCHAR(120),
  tracking_number VARCHAR(160),
  status TEXT NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending','assigned','picked_up','in_transit','delivered','failed','returned','cancelled')),
  delivery_fee_paise BIGINT NOT NULL DEFAULT 0 CHECK (delivery_fee_paise >= 0),
  shipped_at TIMESTAMPTZ,
  delivered_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_shipments_order ON shipments(order_id);
CREATE INDEX idx_shipments_status_created ON shipments(status, created_at DESC);
```

## `refunds`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  order_id                UUID                    NOT NULL, FK →
                                                  `orders(id)` ON DELETE
                                                  RESTRICT

  payment_id              UUID                    NULL, FK →
                                                  `payments(id)` ON
                                                  DELETE RESTRICT

  amount_paise            BIGINT                  NOT NULL, CHECK \> 0

  reason                  TEXT                    NOT NULL

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'requested'`, CHECK IN
                                                  (`'requested'`,
                                                  `'approved'`,
                                                  `'processing'`,
                                                  `'succeeded'`,
                                                  `'failed'`,
                                                  `'rejected'`)

  provider_refund_id      TEXT                    NULL

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  -----------------------------------------------------------------------

``` sql
CREATE TABLE refunds (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID NOT NULL REFERENCES orders(id) ON DELETE RESTRICT,
  payment_id UUID REFERENCES payments(id) ON DELETE RESTRICT,
  amount_paise BIGINT NOT NULL CHECK (amount_paise > 0),
  reason TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'requested'
    CHECK (status IN ('requested','approved','processing','succeeded','failed','rejected')),
  provider_refund_id TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_refunds_order ON refunds(order_id, created_at DESC);
```

## `coupons`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  code                    VARCHAR(60)             NOT NULL, UNIQUE

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'inactive'`, CHECK IN
                                                  (`'active'`,
                                                  `'inactive'`,
                                                  `'expired'`)

  discount_type           TEXT                    NOT NULL, CHECK IN
                                                  (`'fixed'`,
                                                  `'percentage'`)

  discount_value          BIGINT                  NOT NULL, CHECK \> 0

  max_discount_paise      BIGINT                  NULL, CHECK \>= 0

  min_order_paise         BIGINT                  NOT NULL, DEFAULT 0,
                                                  CHECK \>= 0

  usage_limit             INTEGER                 NULL, CHECK \> 0

  per_user_limit          INTEGER                 NULL, CHECK \> 0

  starts_at               TIMESTAMPTZ             NOT NULL

  ends_at                 TIMESTAMPTZ             NOT NULL, CHECK ends_at
                                                  \> starts_at

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  -----------------------------------------------------------------------

``` sql
CREATE TABLE coupons (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  code VARCHAR(60) NOT NULL UNIQUE,
  status TEXT NOT NULL DEFAULT 'inactive' CHECK (status IN ('active','inactive','expired')),
  discount_type TEXT NOT NULL CHECK (discount_type IN ('fixed','percentage')),
  discount_value BIGINT NOT NULL CHECK (discount_value > 0),
  max_discount_paise BIGINT CHECK (max_discount_paise >= 0),
  min_order_paise BIGINT NOT NULL DEFAULT 0 CHECK (min_order_paise >= 0),
  usage_limit INTEGER CHECK (usage_limit > 0),
  per_user_limit INTEGER CHECK (per_user_limit > 0),
  starts_at TIMESTAMPTZ NOT NULL,
  ends_at TIMESTAMPTZ NOT NULL CHECK (ends_at > starts_at),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## `coupon_redemptions`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  coupon_id               UUID                    NOT NULL, FK →
                                                  `coupons(id)` ON DELETE
                                                  RESTRICT

  user_id                 UUID                    NOT NULL, FK →
                                                  `users(id)` ON DELETE
                                                  RESTRICT

  order_id                UUID                    NOT NULL, UNIQUE, FK →
                                                  `orders(id)` ON DELETE
                                                  RESTRICT

  discount_paise          BIGINT                  NOT NULL, CHECK \>= 0

  redeemed_at             TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  -----------------------------------------------------------------------

``` sql
CREATE TABLE coupon_redemptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  coupon_id UUID NOT NULL REFERENCES coupons(id) ON DELETE RESTRICT,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  order_id UUID NOT NULL UNIQUE REFERENCES orders(id) ON DELETE RESTRICT,
  discount_paise BIGINT NOT NULL CHECK (discount_paise >= 0),
  redeemed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_coupon_redemptions_user ON coupon_redemptions(coupon_id, user_id);
```

## `reviews`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  user_id                 UUID                    NOT NULL, FK →
                                                  `users(id)` ON DELETE
                                                  RESTRICT

  product_id              UUID                    NOT NULL, FK →
                                                  `products(id)` ON
                                                  DELETE RESTRICT

  order_item_id           UUID                    NOT NULL, UNIQUE, FK →
                                                  `order_items(id)` ON
                                                  DELETE RESTRICT

  rating                  SMALLINT                NOT NULL, CHECK 1..5

  title                   VARCHAR(160)            NULL

  body                    TEXT                    NULL

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'pending'`, CHECK IN
                                                  (`'pending'`,
                                                  `'published'`,
                                                  `'hidden'`,
                                                  `'rejected'`)

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  -----------------------------------------------------------------------

``` sql
CREATE TABLE reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
  order_item_id UUID NOT NULL UNIQUE REFERENCES order_items(id) ON DELETE RESTRICT,
  rating SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
  title VARCHAR(160),
  body TEXT,
  status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','published','hidden','rejected')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_reviews_product_status_created ON reviews(product_id, status, created_at DESC);
```

## `seller_payouts`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  seller_id               UUID                    NOT NULL, FK →
                                                  `sellers(id)` ON DELETE
                                                  RESTRICT

  order_item_id           UUID                    NOT NULL, FK →
                                                  `order_items(id)` ON
                                                  DELETE RESTRICT

  gross_paise             BIGINT                  NOT NULL, CHECK \>= 0

  commission_paise        BIGINT                  NOT NULL, CHECK \>= 0

  adjustment_paise        BIGINT                  NOT NULL, DEFAULT 0

  net_paise               BIGINT                  NOT NULL

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'pending'`, CHECK IN
                                                  (`'pending'`,
                                                  `'processing'`,
                                                  `'paid'`, `'failed'`,
                                                  `'held'`)

  payout_reference        TEXT                    NULL

  paid_at                 TIMESTAMPTZ             NULL

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  -----------------------------------------------------------------------

``` sql
CREATE TABLE seller_payouts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  seller_id UUID NOT NULL REFERENCES sellers(id) ON DELETE RESTRICT,
  order_item_id UUID NOT NULL REFERENCES order_items(id) ON DELETE RESTRICT,
  gross_paise BIGINT NOT NULL CHECK (gross_paise >= 0),
  commission_paise BIGINT NOT NULL CHECK (commission_paise >= 0),
  adjustment_paise BIGINT NOT NULL DEFAULT 0,
  net_paise BIGINT NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','processing','paid','failed','held')),
  payout_reference TEXT,
  paid_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (order_item_id)
);
CREATE INDEX idx_seller_payouts_seller_status ON seller_payouts(seller_id, status, created_at DESC);
```

## `audit_logs`

  Column          PostgreSQL type   Constraints
  --------------- ----------------- -------------------------------------------
  id              UUID              PRIMARY KEY, DEFAULT `gen_random_uuid()`
  actor_user_id   UUID              NULL, FK → `users(id)` ON DELETE SET NULL
  action          VARCHAR(120)      NOT NULL
  entity_type     VARCHAR(120)      NOT NULL
  entity_id       UUID              NULL
  before_data     JSONB             NULL
  after_data      JSONB             NULL
  ip_address      INET              NULL
  user_agent      TEXT              NULL
  created_at      TIMESTAMPTZ       NOT NULL, DEFAULT `now()`

``` sql
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  actor_user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  action VARCHAR(120) NOT NULL,
  entity_type VARCHAR(120) NOT NULL,
  entity_id UUID,
  before_data JSONB,
  after_data JSONB,
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id, created_at DESC);
CREATE INDEX idx_audit_logs_actor_time ON audit_logs(actor_user_id, created_at DESC);
```

## `idempotency_keys`

  Column            PostgreSQL type   Constraints
  ----------------- ----------------- -------------------------------------------
  id                UUID              PRIMARY KEY, DEFAULT `gen_random_uuid()`
  key               TEXT              NOT NULL, UNIQUE
  scope             VARCHAR(120)      NOT NULL
  user_id           UUID              NULL, FK → `users(id)` ON DELETE SET NULL
  request_hash      TEXT              NOT NULL
  response_status   INTEGER           NULL
  response_body     JSONB             NULL
  resource_id       UUID              NULL
  created_at        TIMESTAMPTZ       NOT NULL, DEFAULT `now()`
  expires_at        TIMESTAMPTZ       NULL

``` sql
CREATE TABLE idempotency_keys (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  key TEXT NOT NULL UNIQUE,
  scope VARCHAR(120) NOT NULL,
  user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  request_hash TEXT NOT NULL,
  response_status INTEGER,
  response_body JSONB,
  resource_id UUID,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at TIMESTAMPTZ
);
CREATE INDEX idx_idempotency_scope_created ON idempotency_keys(scope, created_at DESC);
```

## `districts`

  Column       PostgreSQL type   Constraints
  ------------ ----------------- ---------------------------
  id           SMALLINT          PRIMARY KEY
  code         VARCHAR(20)       NOT NULL, UNIQUE
  name_en      VARCHAR(100)      NOT NULL, UNIQUE
  name_ta      VARCHAR(100)      NOT NULL
  is_active    BOOLEAN           NOT NULL, DEFAULT TRUE
  created_at   TIMESTAMPTZ       NOT NULL, DEFAULT `now()`
  updated_at   TIMESTAMPTZ       NOT NULL, DEFAULT `now()`

``` sql
CREATE TABLE districts (
  id SMALLINT PRIMARY KEY,
  code VARCHAR(20) NOT NULL UNIQUE,
  name_en VARCHAR(100) NOT NULL UNIQUE,
  name_ta VARCHAR(100) NOT NULL,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## `delivery_locations`

  -----------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -----------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  seller_id               UUID                    NULL, FK →
                                                  `sellers(id)` ON DELETE
                                                  SET NULL

  district_id             SMALLINT                NOT NULL, FK →
                                                  `districts(id)`

  name                    VARCHAR(160)            NOT NULL

  address_line1           TEXT                    NOT NULL

  address_line2           TEXT                    NULL

  landmark                TEXT                    NULL

  city                    VARCHAR(120)            NOT NULL

  postal_code             VARCHAR(10)             NOT NULL

  latitude                NUMERIC(9,6)            NOT NULL, CHECK -90..90

  longitude               NUMERIC(9,6)            NOT NULL, CHECK
                                                  -180..180

  location_type           TEXT                    NOT NULL, CHECK IN
                                                  (`'seller_store'`,
                                                  `'hub'`, `'warehouse'`,
                                                  `'partner_hub'`)

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'active'`, CHECK IN
                                                  (`'active'`,
                                                  `'inactive'`)

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT
                                                  `now()`
  -----------------------------------------------------------------------

``` sql
CREATE TABLE delivery_locations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  seller_id UUID REFERENCES sellers(id) ON DELETE SET NULL,
  district_id SMALLINT NOT NULL REFERENCES districts(id) ON DELETE RESTRICT,
  name VARCHAR(160) NOT NULL,
  address_line1 TEXT NOT NULL,
  address_line2 TEXT,
  landmark TEXT,
  city VARCHAR(120) NOT NULL,
  postal_code VARCHAR(10) NOT NULL,
  latitude NUMERIC(9,6) NOT NULL CHECK (latitude BETWEEN -90 AND 90),
  longitude NUMERIC(9,6) NOT NULL CHECK (longitude BETWEEN -180 AND 180),
  location_type TEXT NOT NULL CHECK (location_type IN ('seller_store','hub','warehouse','partner_hub')),
  status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','inactive')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_delivery_locations_district_status ON delivery_locations(district_id, status);
CREATE INDEX idx_delivery_locations_seller ON delivery_locations(seller_id);
```

## `delivery_partners`

  ----------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- ----------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  user_id                 UUID                    NOT NULL, UNIQUE, FK →
                                                  `users(id)` ON DELETE
                                                  RESTRICT

  partner_code            VARCHAR(40)             NOT NULL, UNIQUE

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'pending_verification'`,
                                                  CHECK IN
                                                  (`'pending_verification'`,
                                                  `'active'`, `'paused'`,
                                                  `'suspended'`)

  vehicle_type            TEXT                    NOT NULL, CHECK IN
                                                  (`'bike'`, `'bicycle'`,
                                                  `'van'`, `'e_cart'`,
                                                  `'other'`)

  service_mode            TEXT                    NOT NULL, CHECK IN
                                                  (`'local_bike'`,
                                                  `'local_self_shipment'`,
                                                  `'inter_district'`,
                                                  `'multiple'`)

  home_district_id        SMALLINT                NULL, FK → `districts(id)`

  verified_at             TIMESTAMPTZ             NULL

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  updated_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  ----------------------------------------------------------------------------

``` sql
CREATE TABLE delivery_partners (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE RESTRICT,
  partner_code VARCHAR(40) NOT NULL UNIQUE,
  status TEXT NOT NULL DEFAULT 'pending_verification'
    CHECK (status IN ('pending_verification','active','paused','suspended')),
  vehicle_type TEXT NOT NULL CHECK (vehicle_type IN ('bike','bicycle','van','e_cart','other')),
  service_mode TEXT NOT NULL CHECK (service_mode IN ('local_bike','local_self_shipment','inter_district','multiple')),
  home_district_id SMALLINT REFERENCES districts(id) ON DELETE SET NULL,
  verified_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_delivery_partners_status_mode ON delivery_partners(status, service_mode);
```

## `delivery_partner_service_areas`

  --------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- --------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  partner_id              UUID                    NOT NULL, FK →
                                                  `delivery_partners(id)` ON
                                                  DELETE CASCADE

  district_id             SMALLINT                NULL, FK → `districts(id)`
                                                  ON DELETE CASCADE

  center_latitude         NUMERIC(9,6)            NULL, CHECK -90..90

  center_longitude        NUMERIC(9,6)            NULL, CHECK -180..180

  radius_meters           INTEGER                 NULL, CHECK \> 0

  service_mode            TEXT                    NOT NULL, CHECK IN
                                                  (`'local_bike'`,
                                                  `'local_self_shipment'`,
                                                  `'inter_district'`)

  is_active               BOOLEAN                 NOT NULL, DEFAULT TRUE

  valid_from              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  valid_until             TIMESTAMPTZ             NULL, CHECK valid_until \>
                                                  valid_from

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  --------------------------------------------------------------------------

``` sql
CREATE TABLE delivery_partner_service_areas (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  partner_id UUID NOT NULL REFERENCES delivery_partners(id) ON DELETE CASCADE,
  district_id SMALLINT REFERENCES districts(id) ON DELETE CASCADE,
  center_latitude NUMERIC(9,6) CHECK (center_latitude BETWEEN -90 AND 90),
  center_longitude NUMERIC(9,6) CHECK (center_longitude BETWEEN -180 AND 180),
  radius_meters INTEGER CHECK (radius_meters > 0),
  service_mode TEXT NOT NULL CHECK (service_mode IN ('local_bike','local_self_shipment','inter_district')),
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  valid_from TIMESTAMPTZ NOT NULL DEFAULT now(),
  valid_until TIMESTAMPTZ CHECK (valid_until IS NULL OR valid_until > valid_from),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (district_id IS NOT NULL OR (center_latitude IS NOT NULL AND center_longitude IS NOT NULL))
);
CREATE INDEX idx_partner_areas_active ON delivery_partner_service_areas(partner_id, is_active, service_mode);
CREATE INDEX idx_partner_areas_district ON delivery_partner_service_areas(district_id, is_active);
```

## `delivery_packages`

  ---------------------------------------------------------------------------
  Column                      PostgreSQL type         Constraints
  --------------------------- ----------------------- -----------------------
  id                          UUID                    PRIMARY KEY, DEFAULT
                                                      `gen_random_uuid()`

  code                        VARCHAR(40)             NOT NULL, UNIQUE

  name                        VARCHAR(120)            NOT NULL

  description                 TEXT                    NULL

  package_type                TEXT                    NOT NULL, CHECK IN
                                                      (`'free_local'`,
                                                      `'local_self_ship'`,
                                                      `'inter_district'`)

  pricing_model               TEXT                    NOT NULL, CHECK IN
                                                      (`'free'`, `'flat'`,
                                                      `'distance_band'`,
                                                      `'quote_required'`)

  base_fee_paise              BIGINT                  NULL, CHECK \>= 0

  per_km_fee_paise            BIGINT                  NULL, CHECK \>= 0

  min_distance_meters         INTEGER                 NULL, CHECK \>= 0

  max_distance_meters         INTEGER                 NULL, CHECK \>=
                                                      min_distance_meters

  requires_assigned_partner   BOOLEAN                 NOT NULL, DEFAULT FALSE

  is_active                   BOOLEAN                 NOT NULL, DEFAULT FALSE

  valid_from                  TIMESTAMPTZ             NULL

  valid_until                 TIMESTAMPTZ             NULL, CHECK valid_until
                                                      \> valid_from

  created_at                  TIMESTAMPTZ             NOT NULL, DEFAULT
                                                      `now()`

  updated_at                  TIMESTAMPTZ             NOT NULL, DEFAULT
                                                      `now()`
  ---------------------------------------------------------------------------

``` sql
CREATE TABLE delivery_packages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  code VARCHAR(40) NOT NULL UNIQUE,
  name VARCHAR(120) NOT NULL,
  description TEXT,
  package_type TEXT NOT NULL CHECK (package_type IN ('free_local','local_self_ship','inter_district')),
  pricing_model TEXT NOT NULL CHECK (pricing_model IN ('free','flat','distance_band','quote_required')),
  base_fee_paise BIGINT CHECK (base_fee_paise >= 0),
  per_km_fee_paise BIGINT CHECK (per_km_fee_paise >= 0),
  min_distance_meters INTEGER CHECK (min_distance_meters >= 0),
  max_distance_meters INTEGER CHECK (max_distance_meters >= min_distance_meters),
  requires_assigned_partner BOOLEAN NOT NULL DEFAULT FALSE,
  is_active BOOLEAN NOT NULL DEFAULT FALSE,
  valid_from TIMESTAMPTZ,
  valid_until TIMESTAMPTZ CHECK (valid_until IS NULL OR valid_from IS NULL OR valid_until > valid_from),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## `delivery_package_rules`

  ----------------------------------------------------------------------------
  Column                    PostgreSQL type         Constraints
  ------------------------- ----------------------- --------------------------
  id                        UUID                    PRIMARY KEY, DEFAULT
                                                    `gen_random_uuid()`

  package_id                UUID                    NOT NULL, FK →
                                                    `delivery_packages(id)` ON
                                                    DELETE CASCADE

  origin_district_id        SMALLINT                NULL, FK → `districts(id)`

  destination_district_id   SMALLINT                NULL, FK → `districts(id)`

  max_radius_meters         INTEGER                 NULL, CHECK \> 0

  allowed_service_mode      TEXT                    NOT NULL, CHECK IN
                                                    (`'local_bike'`,
                                                    `'local_self_shipment'`,
                                                    `'inter_district'`)

  priority                  INTEGER                 NOT NULL, DEFAULT 100

  is_active                 BOOLEAN                 NOT NULL, DEFAULT TRUE

  valid_from                TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  valid_until               TIMESTAMPTZ             NULL, CHECK valid_until \>
                                                    valid_from

  created_at                TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  ----------------------------------------------------------------------------

``` sql
CREATE TABLE delivery_package_rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  package_id UUID NOT NULL REFERENCES delivery_packages(id) ON DELETE CASCADE,
  origin_district_id SMALLINT REFERENCES districts(id) ON DELETE RESTRICT,
  destination_district_id SMALLINT REFERENCES districts(id) ON DELETE RESTRICT,
  max_radius_meters INTEGER CHECK (max_radius_meters > 0),
  allowed_service_mode TEXT NOT NULL CHECK (allowed_service_mode IN ('local_bike','local_self_shipment','inter_district')),
  priority INTEGER NOT NULL DEFAULT 100,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  valid_from TIMESTAMPTZ NOT NULL DEFAULT now(),
  valid_until TIMESTAMPTZ CHECK (valid_until IS NULL OR valid_until > valid_from),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_package_rules_lookup ON delivery_package_rules(package_id, is_active, priority);
CREATE INDEX idx_package_rules_district_pair ON delivery_package_rules(origin_district_id, destination_district_id);
```

## `deliveries`

  ----------------------------------------------------------------------------------
  Column                          PostgreSQL type         Constraints
  ------------------------------- ----------------------- --------------------------
  id                              UUID                    PRIMARY KEY, DEFAULT
                                                          `gen_random_uuid()`

  order_id                        UUID                    NOT NULL, FK →
                                                          `orders(id)` ON DELETE
                                                          RESTRICT

  package_id                      UUID                    NOT NULL, FK →
                                                          `delivery_packages(id)` ON
                                                          DELETE RESTRICT

  origin_location_id              UUID                    NOT NULL, FK →
                                                          `delivery_locations(id)`
                                                          ON DELETE RESTRICT

  destination_address_snapshot    JSONB                   NOT NULL

  destination_district_id         SMALLINT                NULL, FK → `districts(id)`
                                                          ON DELETE RESTRICT

  destination_latitude            NUMERIC(9,6)            NULL, CHECK -90..90

  destination_longitude           NUMERIC(9,6)            NULL, CHECK -180..180

  straight_line_distance_meters   INTEGER                 NULL, CHECK \>= 0

  route_distance_meters           INTEGER                 NULL, CHECK \>= 0

  quoted_fee_paise                BIGINT                  NOT NULL, CHECK \>= 0

  final_fee_paise                 BIGINT                  NULL, CHECK \>= 0

  status                          TEXT                    NOT NULL, DEFAULT
                                                          `'pending'`, CHECK IN
                                                          (`'pending'`,
                                                          `'assigned'`,
                                                          `'accepted'`,
                                                          `'picked_up'`,
                                                          `'in_transit'`,
                                                          `'delivered'`, `'failed'`,
                                                          `'cancelled'`,
                                                          `'returned'`)

  rule_version                    VARCHAR(80)             NULL

  estimated_delivery_at           TIMESTAMPTZ             NULL

  picked_up_at                    TIMESTAMPTZ             NULL

  delivered_at                    TIMESTAMPTZ             NULL

  created_at                      TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  updated_at                      TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  ----------------------------------------------------------------------------------

``` sql
CREATE TABLE deliveries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID NOT NULL REFERENCES orders(id) ON DELETE RESTRICT,
  package_id UUID NOT NULL REFERENCES delivery_packages(id) ON DELETE RESTRICT,
  origin_location_id UUID NOT NULL REFERENCES delivery_locations(id) ON DELETE RESTRICT,
  destination_address_snapshot JSONB NOT NULL,
  destination_district_id SMALLINT REFERENCES districts(id) ON DELETE RESTRICT,
  destination_latitude NUMERIC(9,6) CHECK (destination_latitude BETWEEN -90 AND 90),
  destination_longitude NUMERIC(9,6) CHECK (destination_longitude BETWEEN -180 AND 180),
  straight_line_distance_meters INTEGER CHECK (straight_line_distance_meters >= 0),
  route_distance_meters INTEGER CHECK (route_distance_meters >= 0),
  quoted_fee_paise BIGINT NOT NULL CHECK (quoted_fee_paise >= 0),
  final_fee_paise BIGINT CHECK (final_fee_paise >= 0),
  status TEXT NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending','assigned','accepted','picked_up','in_transit','delivered','failed','cancelled','returned')),
  rule_version VARCHAR(80),
  estimated_delivery_at TIMESTAMPTZ,
  picked_up_at TIMESTAMPTZ,
  delivered_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_deliveries_status_created ON deliveries(status, created_at DESC);
CREATE INDEX idx_deliveries_order ON deliveries(order_id);
CREATE INDEX idx_deliveries_origin ON deliveries(origin_location_id, created_at DESC);
```

## `delivery_assignments`

  -------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- -------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  delivery_id             UUID                    NOT NULL, FK →
                                                  `deliveries(id)` ON
                                                  DELETE CASCADE

  partner_id              UUID                    NOT NULL, FK →
                                                  `delivery_partners(id)`
                                                  ON DELETE RESTRICT

  assigned_by_user_id     UUID                    NULL, FK → `users(id)` ON
                                                  DELETE SET NULL

  status                  TEXT                    NOT NULL, DEFAULT
                                                  `'offered'`, CHECK IN
                                                  (`'offered'`,
                                                  `'accepted'`,
                                                  `'rejected'`,
                                                  `'expired'`,
                                                  `'cancelled'`,
                                                  `'completed'`)

  assignment_sequence     INTEGER                 NOT NULL, CHECK \> 0

  offered_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  responded_at            TIMESTAMPTZ             NULL

  completed_at            TIMESTAMPTZ             NULL

  rejection_reason        TEXT                    NULL

  created_at              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  -------------------------------------------------------------------------

``` sql
CREATE TABLE delivery_assignments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  delivery_id UUID NOT NULL REFERENCES deliveries(id) ON DELETE CASCADE,
  partner_id UUID NOT NULL REFERENCES delivery_partners(id) ON DELETE RESTRICT,
  assigned_by_user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  status TEXT NOT NULL DEFAULT 'offered'
    CHECK (status IN ('offered','accepted','rejected','expired','cancelled','completed')),
  assignment_sequence INTEGER NOT NULL CHECK (assignment_sequence > 0),
  offered_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  responded_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  rejection_reason TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (delivery_id, assignment_sequence)
);
CREATE INDEX idx_assignments_delivery_sequence ON delivery_assignments(delivery_id, assignment_sequence DESC);
CREATE INDEX idx_assignments_partner_status ON delivery_assignments(partner_id, status);
CREATE UNIQUE INDEX uq_one_active_delivery_assignment ON delivery_assignments(delivery_id)
  WHERE status IN ('offered','accepted');
```

## `delivery_status_events`

  ----------------------------------------------------------------------------
  Column                  PostgreSQL type         Constraints
  ----------------------- ----------------------- ----------------------------
  id                      UUID                    PRIMARY KEY, DEFAULT
                                                  `gen_random_uuid()`

  delivery_id             UUID                    NOT NULL, FK →
                                                  `deliveries(id)` ON DELETE
                                                  CASCADE

  assignment_id           UUID                    NULL, FK →
                                                  `delivery_assignments(id)`
                                                  ON DELETE SET NULL

  old_status              TEXT                    NULL

  new_status              TEXT                    NOT NULL

  actor_user_id           UUID                    NULL, FK → `users(id)` ON
                                                  DELETE SET NULL

  event_time              TIMESTAMPTZ             NOT NULL, DEFAULT `now()`

  notes                   TEXT                    NULL

  metadata                JSONB                   NOT NULL, DEFAULT `'{}'`
  ----------------------------------------------------------------------------

``` sql
CREATE TABLE delivery_status_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  delivery_id UUID NOT NULL REFERENCES deliveries(id) ON DELETE CASCADE,
  assignment_id UUID REFERENCES delivery_assignments(id) ON DELETE SET NULL,
  old_status TEXT,
  new_status TEXT NOT NULL,
  actor_user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  event_time TIMESTAMPTZ NOT NULL DEFAULT now(),
  notes TEXT,
  metadata JSONB NOT NULL DEFAULT '{}'::jsonb
);
CREATE INDEX idx_delivery_events_timeline ON delivery_status_events(delivery_id, event_time);
```

## `delivery_price_quotes`

  ----------------------------------------------------------------------------
  Column                    PostgreSQL type         Constraints
  ------------------------- ----------------------- --------------------------
  id                        UUID                    PRIMARY KEY, DEFAULT
                                                    `gen_random_uuid()`

  package_id                UUID                    NOT NULL, FK →
                                                    `delivery_packages(id)` ON
                                                    DELETE RESTRICT

  origin_location_id        UUID                    NOT NULL, FK →
                                                    `delivery_locations(id)`
                                                    ON DELETE RESTRICT

  destination_district_id   SMALLINT                NULL, FK → `districts(id)`
                                                    ON DELETE RESTRICT

  distance_meters           INTEGER                 NULL, CHECK \>= 0

  quoted_fee_paise          BIGINT                  NOT NULL, CHECK \>= 0

  rule_version              VARCHAR(80)             NOT NULL

  quote_payload             JSONB                   NOT NULL, DEFAULT `'{}'`

  expires_at                TIMESTAMPTZ             NOT NULL

  created_at                TIMESTAMPTZ             NOT NULL, DEFAULT `now()`
  ----------------------------------------------------------------------------

``` sql
CREATE TABLE delivery_price_quotes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  package_id UUID NOT NULL REFERENCES delivery_packages(id) ON DELETE RESTRICT,
  origin_location_id UUID NOT NULL REFERENCES delivery_locations(id) ON DELETE RESTRICT,
  destination_district_id SMALLINT REFERENCES districts(id) ON DELETE RESTRICT,
  distance_meters INTEGER CHECK (distance_meters >= 0),
  quoted_fee_paise BIGINT NOT NULL CHECK (quoted_fee_paise >= 0),
  rule_version VARCHAR(80) NOT NULL,
  quote_payload JSONB NOT NULL DEFAULT '{}'::jsonb,
  expires_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_delivery_quotes_expiry ON delivery_price_quotes(expires_at);
```

## `districts` --- Tamil Nadu seed rows

    id code              name_en           name_ta
  ---- ----------------- ----------------- ----------------
     1 ARIYALUR          Ariyalur          அரியலூர்
     2 CHENGALPATTU      Chengalpattu      செங்கல்பட்டு
     3 CHENNAI           Chennai           சென்னை
     4 COIMBATORE        Coimbatore        கோயம்புத்தூர்
     5 CUDDALORE         Cuddalore         கடலூர்
     6 DHARMAPURI        Dharmapuri        தர்மபுரி
     7 DINDIGUL          Dindigul          திண்டுக்கல்
     8 ERODE             Erode             ஈரோடு
     9 KALLAKURICHI      Kallakurichi      கள்ளக்குறிச்சி
    10 KANCHEEPURAM      Kancheepuram      காஞ்சிபுரம்
    11 KANNIYAKUMARI     Kanniyakumari     கன்னியாகுமரி
    12 KARUR             Karur             கரூர்
    13 KRISHNAGIRI       Krishnagiri       கிருஷ்ணகிரி
    14 MADURAI           Madurai           மதுரை
    15 MAYILADUTHURAI    Mayiladuthurai    மயிலாடுதுறை
    16 NAGAPATTINAM      Nagapattinam      நாகப்பட்டினம்
    17 NAMAKKAL          Namakkal          நாமக்கல்
    18 NILGIRIS          Nilgiris          நீலகிரி
    19 PERAMBALUR        Perambalur        பெரம்பலூர்
    20 PUDUKKOTTAI       Pudukkottai       புதுக்கோட்டை
    21 RAMANATHAPURAM    Ramanathapuram    இராமநாதபுரம்
    22 RANIPET           Ranipet           ராணிப்பேட்டை
    23 SALEM             Salem             சேலம்
    24 SIVAGANGA         Sivaganga         சிவகங்கை
    25 TENKASI           Tenkasi           தென்காசி
    26 THANJAVUR         Thanjavur         தஞ்சாவூர்
    27 THENI             Theni             தேனி
    28 THOOTHUKUDI       Thoothukudi       தூத்துக்குடி
    29 TIRUCHIRAPPALLI   Tiruchirappalli   திருச்சிராப்பள்ளி
    30 TIRUNELVELI       Tirunelveli       திருநெல்வேலி
    31 TIRUPATHUR        Tirupathur        திருப்பத்தூர்
    32 TIRUPPUR          Tiruppur          திருப்பூர்
    33 TIRUVALLUR        Tiruvallur        திருவள்ளூர்
    34 TIRUVANNAMALAI    Tiruvannamalai    திருவண்ணாமலை
    35 TIRUVARUR         Tiruvarur         திருவாரூர்
    36 VELLORE           Vellore           வேலூர்
    37 VILUPPURAM        Viluppuram        விழுப்புரம்
    38 VIRUDHUNAGAR      Virudhunagar      விருதுநகர்

``` sql
INSERT INTO districts (id, code, name_en, name_ta) VALUES
(1,'ARIYALUR','Ariyalur','அரியலூர்'),
(2,'CHENGALPATTU','Chengalpattu','செங்கல்பட்டு'),
(3,'CHENNAI','Chennai','சென்னை'),
(4,'COIMBATORE','Coimbatore','கோயம்புத்தூர்'),
(5,'CUDDALORE','Cuddalore','கடலூர்'),
(6,'DHARMAPURI','Dharmapuri','தர்மபுரி'),
(7,'DINDIGUL','Dindigul','திண்டுக்கல்'),
(8,'ERODE','Erode','ஈரோடு'),
(9,'KALLAKURICHI','Kallakurichi','கள்ளக்குறிச்சி'),
(10,'KANCHEEPURAM','Kancheepuram','காஞ்சிபுரம்'),
(11,'KANNIYAKUMARI','Kanniyakumari','கன்னியாகுமரி'),
(12,'KARUR','Karur','கரூர்'),
(13,'KRISHNAGIRI','Krishnagiri','கிருஷ்ணகிரி'),
(14,'MADURAI','Madurai','மதுரை'),
(15,'MAYILADUTHURAI','Mayiladuthurai','மயிலாடுதுறை'),
(16,'NAGAPATTINAM','Nagapattinam','நாகப்பட்டினம்'),
(17,'NAMAKKAL','Namakkal','நாமக்கல்'),
(18,'NILGIRIS','Nilgiris','நீலகிரி'),
(19,'PERAMBALUR','Perambalur','பெரம்பலூர்'),
(20,'PUDUKKOTTAI','Pudukkottai','புதுக்கோட்டை'),
(21,'RAMANATHAPURAM','Ramanathapuram','இராமநாதபுரம்'),
(22,'RANIPET','Ranipet','ராணிப்பேட்டை'),
(23,'SALEM','Salem','சேலம்'),
(24,'SIVAGANGA','Sivaganga','சிவகங்கை'),
(25,'TENKASI','Tenkasi','தென்காசி'),
(26,'THANJAVUR','Thanjavur','தஞ்சாவூர்'),
(27,'THENI','Theni','தேனி'),
(28,'THOOTHUKUDI','Thoothukudi','தூத்துக்குடி'),
(29,'TIRUCHIRAPPALLI','Tiruchirappalli','திருச்சிராப்பள்ளி'),
(30,'TIRUNELVELI','Tirunelveli','திருநெல்வேலி'),
(31,'TIRUPATHUR','Tirupathur','திருப்பத்தூர்'),
(32,'TIRUPPUR','Tiruppur','திருப்பூர்'),
(33,'TIRUVALLUR','Tiruvallur','திருவள்ளூர்'),
(34,'TIRUVANNAMALAI','Tiruvannamalai','திருவண்ணாமலை'),
(35,'TIRUVARUR','Tiruvarur','திருவாரூர்'),
(36,'VELLORE','Vellore','வேலூர்'),
(37,'VILUPPURAM','Viluppuram','விழுப்புரம்'),
(38,'VIRUDHUNAGAR','Virudhunagar','விருதுநகர்')
ON CONFLICT (id) DO NOTHING;
```

## Cross-table foreign-key additions

``` sql
ALTER TABLE orders
  ADD CONSTRAINT fk_orders_coupon
  FOREIGN KEY (coupon_id) REFERENCES coupons(id) ON DELETE SET NULL;

ALTER TABLE sellers
  ADD CONSTRAINT fk_sellers_pickup_location
  FOREIGN KEY (pickup_address_id) REFERENCES delivery_locations(id) ON DELETE SET NULL;
```

## PostgreSQL extensions

``` sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS citext;
```
