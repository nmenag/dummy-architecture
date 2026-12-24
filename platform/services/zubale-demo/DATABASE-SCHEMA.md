# zubale-demo database schema

## Tables

### dummies

Persisted `dummies` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `description` | `text` | YES | — | Stored `description` value |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `is_active` | `boolean` | YES | — | Stored `is_active` value |
| `name` | `text` | YES | — | Stored `name` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `dummies_pkey` | `id` | PRIMARY KEY | |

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

### categories

Persisted `categories` rows extracted from the service schema.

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
| `categories_pkey` | `id` | PRIMARY KEY | |

### warehouses

Persisted `warehouses` rows extracted from the service schema.

**Data warehouse**

| DW exposed | Participation |
|------------|---------------|
| No | none |

| Column | Type | Nullable | Default | Description |
|--------|------|----------|---------|-------------|
| `code` | `text` | YES | — | Stored `code` value |
| `created_at` | `timestamptz` | NO | `CURRENT_TIMESTAMP` | When the row was created |
| `id` | `uuid` | NO | `gen_random_uuid()` | Primary key |
| `name` | `text` | YES | — | Stored `name` value |

#### Indexes

| Name | Columns | Type | Notes |
|------|---------|------|-------|
| `warehouses_pkey` | `id` | PRIMARY KEY | |



