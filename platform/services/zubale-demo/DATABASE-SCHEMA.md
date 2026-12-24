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

### returns

Persisted `returns` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `reason` | `text` | YES | — | Stored `reason` value |
| `shipment_id` | `uuid` | YES | — | Stored `shipment_id` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `returns_pkey` | `id` | PRIMARY KEY | |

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






