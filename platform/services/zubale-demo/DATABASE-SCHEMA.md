# zubale-demo database schema

## Tables

### items

Persisted `items` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `description` | `text` | YES | — | Stored `description` value |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `name` | `text` | YES | — | Stored `name` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `items_pkey` | `id` | PRIMARY KEY | |

### purchase_orders

Persisted `purchase_orders` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `status` | `text` | YES | — | Stored `status` value |
| `supplier_id` | `uuid` | YES | — | Stored `supplier_id` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `purchase_orders_pkey` | `id` | PRIMARY KEY | |

### suppliers

Persisted `suppliers` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `email` | `text` | YES | — | Stored `email` value |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `name` | `text` | YES | — | Stored `name` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `suppliers_pkey` | `id` | PRIMARY KEY | |

### shipments

Persisted `shipments` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `status` | `text` | YES | — | Stored `status` value |
| `tracking_code` | `text` | YES | — | Stored `tracking_code` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `shipments_pkey` | `id` | PRIMARY KEY | |

### invoices

Persisted `invoices` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `number` | `text` | YES | — | Stored `number` value |
| `total_cents` | `text` | YES | — | Stored `total_cents` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `invoices_pkey` | `id` | PRIMARY KEY | |

### payments

Persisted `payments` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `amount_cents` | `text` | YES | — | Stored `amount_cents` value |
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `invoice_id` | `uuid` | YES | — | Stored `invoice_id` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `payments_pkey` | `id` | PRIMARY KEY | |

### customers

Persisted `customers` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `email` | `text` | YES | — | Stored `email` value |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `name` | `text` | YES | — | Stored `name` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `customers_pkey` | `id` | PRIMARY KEY | |

### discounts

Persisted `discounts` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `code` | `text` | YES | — | Stored `code` value |
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `customer_id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `id` | `uuid` | YES | — | Stored `id` value |
| `percent_off` | `text` | YES | — | Stored `percent_off` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `discounts_pkey` | `customer_id` | PRIMARY KEY | |

### notifications

Persisted `notifications` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `channel` | `text` | YES | — | Stored `channel` value |
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `customer_id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `id` | `uuid` | YES | — | Stored `id` value |
| `message` | `text` | YES | — | Stored `message` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `notifications_pkey` | `customer_id` | PRIMARY KEY | |

### reviews

Persisted `reviews` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `comment` | `text` | YES | — | Stored `comment` value |
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `customer_id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `id` | `uuid` | YES | — | Stored `id` value |
| `rating` | `text` | YES | — | Stored `rating` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `reviews_pkey` | `customer_id` | PRIMARY KEY | |

### subscriptions

Persisted `subscriptions` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `customer_id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `id` | `uuid` | YES | — | Stored `id` value |
| `plan` | `text` | YES | — | Stored `plan` value |
| `status` | `text` | YES | — | Stored `status` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `subscriptions_pkey` | `customer_id` | PRIMARY KEY | |

### coupons

Persisted `coupons` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `code` | `text` | YES | — | Stored `code` value |
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `discount_cents` | `text` | YES | — | Stored `discount_cents` value |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `coupons_pkey` | `id` | PRIMARY KEY | |

### loyalty_points

Persisted `loyalty_points` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `customer_id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `id` | `uuid` | YES | — | Stored `id` value |
| `points` | `text` | YES | — | Stored `points` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `loyalty_points_pkey` | `customer_id` | PRIMARY KEY | |
