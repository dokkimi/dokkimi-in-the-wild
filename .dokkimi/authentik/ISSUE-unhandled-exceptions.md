## GET /api/v3/events/events/top_per_user/ returns 500 on non-numeric or negative top_n query parameter

### What we observed

The `top_per_user` endpoint crashes with an unhandled server error when the `top_n` query parameter is not a positive integer. Both a non-numeric value and a negative number trigger HTTP 500 responses.

**1. Non-numeric value causes unhandled ValueError**

We sent `GET /api/v3/events/events/top_per_user/?top_n=abc`. Expected: 400 with a validation message. Got: 500 Internal Server Error. The string `"abc"` cannot be converted to an integer, and the endpoint does not handle the conversion failure.

**2. Negative value causes unhandled AssertionError**

We sent `GET /api/v3/events/events/top_per_user/?top_n=-5`. Expected: 400 with a validation message, or at minimum a clamped result. Got: 500 Internal Server Error. The negative integer parses fine but the resulting negative slice operation on the database query is not supported, causing the server to crash.

For comparison, `top_n=15` (default), `top_n=1`, and `top_n=999999999` all return 200 with valid results — the endpoint only fails on values that are non-numeric or negative.

### Impact

- Any authenticated user can trigger repeated 500 errors on this endpoint, polluting error-monitoring systems and potentially masking real errors
- Automated dashboards or monitoring integrations that pass user-controlled values into `top_n` (e.g., from URL parameters or config files) will crash silently if a non-numeric or negative value is introduced
- In deployments where error responses include stack traces (debug mode), the 500 could leak internal implementation details

### Steps to reproduce

**Environment:**

- `ghcr.io/goauthentik/server:2026.5.3` (server + worker containers)
- PostgreSQL 16
- Env vars: `AUTHENTIK_BOOTSTRAP_TOKEN=dokkimi-bootstrap-api-token`, `AUTHENTIK_BOOTSTRAP_EMAIL=admin@dokkimi.test`, `AUTHENTIK_BOOTSTRAP_PASSWORD=DokkimiAdmin123!`, `AUTHENTIK_DISABLE_UPDATE_CHECK=true`

**Setup:**

Authentik self-initializes on first boot with migrations and bootstrap admin provisioning. No manual database seeding required. The endpoint requires an authenticated user — all requests use the bootstrap token.

**Control — valid top_n:**

```
GET /api/v3/events/events/top_per_user/?top_n=15
Authorization: Bearer dokkimi-bootstrap-api-token
```

Returns 200 with a JSON array of user event counts. This confirms the endpoint is functional and the authentication token is valid.

Additional valid inputs that return 200:

```
GET /api/v3/events/events/top_per_user/?top_n=1
Authorization: Bearer dokkimi-bootstrap-api-token
```

```
GET /api/v3/events/events/top_per_user/?top_n=999999999
Authorization: Bearer dokkimi-bootstrap-api-token
```

Both return 200 — extremely large values are handled gracefully. Only non-numeric and negative values trigger the crash.

**Bug 1 — non-numeric top_n:**

```
GET /api/v3/events/events/top_per_user/?top_n=abc
Authorization: Bearer dokkimi-bootstrap-api-token
```

Returns 500 Internal Server Error.

**Bug 2 — negative top_n:**

```
GET /api/v3/events/events/top_per_user/?top_n=-5
Authorization: Bearer dokkimi-bootstrap-api-token
```

Returns 500 Internal Server Error.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/authentik](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/authentik) — `dokkimi run` reproduces it from scratch.
