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


