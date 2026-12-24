# zubale-demo API contract

### GET /api/v1/dummy/:id

## Dummy

### GET /api/v1/dummy/items

GET `/api/v1/dummy/items`.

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

### POST /api/v1/dummy

POST `/api/v1/dummy`.

**Authentication:** Keycloak JWT unless the controller marks the route anonymous

**Request:**

```json
{
  "description": "example",
  "name": "example",
  "description": "example",
  "age": "example"
}
```

**Response (201):**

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

## Categories

### GET /api/v1/categories

GET `/api/v1/categories`.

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
