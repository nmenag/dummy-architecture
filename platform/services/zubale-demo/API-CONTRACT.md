# zubale-demo API contract

## Health

### GET /health/liveness

Liveness probe. Returns `200` when the check succeeds.

**Authentication:** none

**Response (200):**

```json
{
  "status": "ok",
  "info": {},
  "error": {},
  "details": {}
}
```

**Errors:** none — liveness does not fail when dependencies are unavailable.

### GET /health/readiness

Readiness probe. Returns `200` when the check succeeds.

**Authentication:** none

**Response (200):**

```json
{
  "status": "ok",
  "info": {},
  "error": {},
  "details": {}
}
```

**Errors:** `503` — a dependency required for traffic is not ready.

## Items

### GET /api/v1/items

GET `/api/v1/items`.

**Authentication:** Keycloak JWT unless the controller marks the route anonymous

**Response (200):**

```json
{
  "message": "Request completed successfully",
  "data": {}
}
```

**Errors:**

| Status | Code | When |
|--------|------|------|
| `401` | `unauthorized` | Missing or invalid JWT |

## Warehouses

### GET /api/v1/warehouses

GET `/api/v1/warehouses`.

**Authentication:** Keycloak JWT unless the controller marks the route anonymous

**Response (200):**

```json
{
  "message": "Request completed successfully",
  "data": {}
}
```

**Errors:**

| Status | Code | When |
|--------|------|------|
| `401` | `unauthorized` | Missing or invalid JWT |
