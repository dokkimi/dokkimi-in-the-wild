## PATCH /api/v3/core/users/ returns 200 for fields that are silently ignored or produce irreversible state

### What we observed

The user PATCH endpoint accepts fields and returns HTTP 200 (success) in cases where it either silently discards the change or applies a state transition that permanently locks the user record. In both cases the API gives no indication that anything unusual happened.

**1. `is_superuser` field silently dropped**

We sent `PATCH /api/v3/core/users/{id}/` with `{"is_superuser": true}`. The API returned 200. We then fetched the user with GET and found `is_superuser` was still `false`. The field was accepted without error and silently discarded. Expected: either apply the change, or return 400 indicating the field is read-only.

**2. User type changeable to `internal_service_account`, permanently locking the record**

We sent `PATCH /api/v3/core/users/{id}/` with `{"type": "internal_service_account"}`. The API returned 200 and the type was applied. Every subsequent PATCH to that user now returns 400 with a message indicating internal service account users cannot be modified. The user record is permanently locked from API-level changes. Expected: the API should reject the type change (it already blocks creating new users as `internal_service_account` and blocks changing away from `internal_service_account`, but does not block changing to it).

We also confirmed that type changes to `service_account` and `external` succeed via the same PATCH endpoint — these may have licensing implications since Authentik counts internal vs external users differently.

### Impact

- Admin automations that set `is_superuser` via PATCH silently fail — the API confirms success but the privilege is never granted, leaving users without expected access
- A compromised admin token (or a malicious co-admin) can permanently lock any user account from API modification by setting its type to `internal_service_account`
- Unrestricted type changes between `internal`, `external`, and `service_account` can skew license usage counts

### Steps to reproduce

**Environment:**

- `ghcr.io/goauthentik/server:2026.5.3` (server + worker containers)
- PostgreSQL 16
- Env vars: `AUTHENTIK_BOOTSTRAP_TOKEN=dokkimi-bootstrap-api-token`, `AUTHENTIK_BOOTSTRAP_EMAIL=admin@dokkimi.test`, `AUTHENTIK_BOOTSTRAP_PASSWORD=DokkimiAdmin123!`, `AUTHENTIK_DISABLE_UPDATE_CHECK=true`

**Setup:**

Authentik self-initializes on first boot: it runs migrations, creates the bootstrap admin user (`akadmin`), and provisions the bootstrap API token. No manual database seeding is required. All requests use the bootstrap token for authentication.

Create a test user:

```
POST /api/v3/core/users/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "username": "patchtest",
  "name": "Patch Test User",
  "email": "patchtest@dokkimi.test",
  "is_active": true,
  "path": "users"
}
```

Returns 201 with the user object. Note the `pk` value (used as `{userId}` below).

**Control — valid PATCH:**

```
PATCH /api/v3/core/users/{userId}/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "name": "Updated Name"
}
```

Returns 200 with `"name": "Updated Name"` in the response body. A subsequent GET confirms the name persisted. This proves the endpoint accepts PATCH requests normally.

**Bug 1 — is_superuser silently ignored:**

```
PATCH /api/v3/core/users/{userId}/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "is_superuser": true
}
```

Returns 200. The response body includes `"is_superuser": false` — the field was not applied despite the success status.

Verification:

```
GET /api/v3/core/users/{userId}/
Authorization: Bearer dokkimi-bootstrap-api-token
```

Returns 200 with `"is_superuser": false`. The change was silently discarded.

**Bug 2 — type change to internal_service_account locks the user:**

Step 1 — Change type:

```
PATCH /api/v3/core/users/{userId}/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "type": "internal_service_account"
}
```

Returns 200. The response body shows `"type": "internal_service_account"`.

Step 2 — Attempt any subsequent modification:

```
PATCH /api/v3/core/users/{userId}/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "name": "Any Change"
}
```

Returns 400. The user is now permanently locked from API modification.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/authentik](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/authentik) — `dokkimi run` reproduces it from scratch.
