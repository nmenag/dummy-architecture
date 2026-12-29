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

## Purchase-orders

### GET /api/v1/purchase-orders

GET `/api/v1/purchase-orders`.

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

## Suppliers

### GET /api/v1/suppliers

GET `/api/v1/suppliers`.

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

## Shipments

### GET /api/v1/shipments

GET `/api/v1/shipments`.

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

## Invoices

### GET /api/v1/invoices

GET `/api/v1/invoices`.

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

## Payments

### GET /api/v1/payments

GET `/api/v1/payments`.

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

## Customers

### GET /api/v1/customers

GET `/api/v1/customers`.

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

## Discounts

### GET /api/v1/discounts

GET `/api/v1/discounts`.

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

## Notifications

### GET /api/v1/notifications

GET `/api/v1/notifications`.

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

## Reviews

### GET /api/v1/reviews

GET `/api/v1/reviews`.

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

## Subscriptions

### GET /api/v1/subscriptions

GET `/api/v1/subscriptions`.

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

## Coupons

### GET /api/v1/coupons

GET `/api/v1/coupons`.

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

## Loyalty-points

### GET /api/v1/loyalty-points

GET `/api/v1/loyalty-points`.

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
