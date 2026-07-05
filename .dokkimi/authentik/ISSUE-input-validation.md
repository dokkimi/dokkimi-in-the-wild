## Missing input validation on token keys, service account usernames, token expiry dates, and token creation for deactivated users

### What we observed

Several API endpoints accept inputs that should be rejected, creating objects with problematic state. All four cases return success status codes (200, 201, or 204) with no indication that the input is invalid.

**1. Single-character token key accepted**

We called `POST /api/v3/core/tokens/{identifier}/set_key/` with `{"key": "a"}`. The endpoint returned 204 (success). An empty key is correctly rejected with 400, but there is no minimum length enforced beyond "not empty." A single-character API token key has only 62 possible values (alphanumeric) and is trivially brute-forceable.

**2. Service account creation accepts special characters in username**

We called `POST /api/v3/core/users/service_account/` with names containing spaces, HTML tags, and path traversal sequences. All were accepted and stored verbatim as the username:

| Input                           | Response |
| ------------------------------- | -------- |
| `"service with spaces"`        | 200      |
| `"<script>alert(1)</script>"`  | 200      |
| `"../../../etc/passwd"`        | 200      |

Regular user creation via `POST /api/v3/core/users/` correctly validates usernames against Django's `UnicodeUsernameValidator`. The service account endpoint bypasses this validation.

**3. Token with past expiry date accepted**

We called `POST /api/v3/core/tokens/` with `{"intent": "app_password", "expires": "2020-01-01T00:00:00Z"}`. The endpoint returned 201. The token is created already expired. The API validates that the expiry does not exceed a maximum lifetime, but does not check whether the expiry is in the past.

**4. Token created for deactivated user**

We deactivated a user (confirmed their existing token returns 403), then called `POST /api/v3/core/tokens/` with that user's ID. The endpoint returned 201, creating a new API token for the inactive user. Expected: 400, since the target user cannot authenticate.

### Impact

- A single-character token key is brute-forceable in under 100 attempts — API tokens are the primary authentication mechanism for automated access to Authentik
- HTML in usernames can trigger stored XSS if rendered unescaped in admin UIs, integration dashboards, or audit logs
- Path traversal sequences in usernames could confuse LDAP outposts or file-based integrations that construct paths from usernames
- Creating already-expired tokens pollutes the token list and can silently break automations that compute expiry dates (off-by-one timezone bugs would produce dead tokens with no error)
- Tokens for deactivated users create misleading state — an admin reviewing tokens sees active tokens for disabled accounts, making it harder to audit actual access

### Steps to reproduce

**Environment:**

- `ghcr.io/goauthentik/server:2026.5.3` (server + worker containers)
- PostgreSQL 16
- Env vars: `AUTHENTIK_BOOTSTRAP_TOKEN=dokkimi-bootstrap-api-token`, `AUTHENTIK_BOOTSTRAP_EMAIL=admin@dokkimi.test`, `AUTHENTIK_BOOTSTRAP_PASSWORD=DokkimiAdmin123!`, `AUTHENTIK_DISABLE_UPDATE_CHECK=true`

**Setup:**

Authentik self-initializes on first boot with migrations and bootstrap admin provisioning. No manual database seeding required. All requests use the bootstrap token.

For bugs 1 and 3, create a token first:

```
POST /api/v3/core/tokens/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "identifier": "test-validation-token",
  "intent": "api"
}
```

Returns 201.

For bug 4, create and deactivate a user:

```
POST /api/v3/core/users/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "username": "deactivation-test-user",
  "name": "Deactivation Test User",
  "email": "deact@dokkimi.test",
  "is_active": true,
  "path": "users"
}
```

Returns 201. Note the `pk` value as `{userId}`. Then deactivate:

```
PATCH /api/v3/core/users/{userId}/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "is_active": false
}
```

Returns 200 with `"is_active": false`.

**Control — empty token key correctly rejected:**

```
POST /api/v3/core/tokens/test-validation-token/set_key/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "key": ""
}
```

Returns 400. This confirms the endpoint does validate input — it just lacks a minimum length check.

**Control — regular user creation validates username:**

```
POST /api/v3/core/users/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "username": "has spaces",
  "name": "Test",
  "email": "test@dokkimi.test",
  "path": "users"
}
```

Returns 400 with a validation error on the username field. This confirms username validation exists for normal user creation.

**Bug 1 — single-character token key:**

```
POST /api/v3/core/tokens/test-validation-token/set_key/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "key": "a"
}
```

Returns 204 (success). The token key is now a single character.

**Bug 2 — special characters in service account username:**

```
POST /api/v3/core/users/service_account/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "name": "<script>alert(1)</script>",
  "create_group": false
}
```

Returns 200. The response body shows `"username": "<script>alert(1)</script>"` stored verbatim.

Additional variants that also return 200:

```
POST /api/v3/core/users/service_account/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "name": "../../../etc/passwd",
  "create_group": false
}
```

```
POST /api/v3/core/users/service_account/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "name": "service with spaces",
  "create_group": false
}
```

Both return 200 with the input stored as the username.

**Bug 3 — past expiry date:**

```
POST /api/v3/core/tokens/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "identifier": "test-past-expiry-token",
  "intent": "app_password",
  "expires": "2020-01-01T00:00:00Z"
}
```

Returns 201. The token is created with an expiry date six years in the past.

**Bug 4 — token for deactivated user:**

First confirm the deactivated user's existing token is rejected:

```
GET /api/v3/core/users/me/
Authorization: Bearer {deactivated-user-token-key}
```

Returns 403 (correct — the user is inactive).

Now create a new token for that same deactivated user:

```
POST /api/v3/core/tokens/
Authorization: Bearer dokkimi-bootstrap-api-token
Content-Type: application/json

{
  "identifier": "deact-user-new-token",
  "intent": "api",
  "user": {userId}
}
```

Returns 201 (success). A new token is created for a user that cannot authenticate.

**API verification:**

```
GET /api/v3/core/tokens/test-validation-token/view_key/
Authorization: Bearer dokkimi-bootstrap-api-token
```

Returns 200 with `"key": "a"` — confirming the single-character key persisted.

```
GET /api/v3/core/users/?search=script
Authorization: Bearer dokkimi-bootstrap-api-token
```

Returns 200 with the `<script>alert(1)</script>` username in the results — confirming the unsanitized username persisted.

```
GET /api/v3/core/tokens/test-past-expiry-token/
Authorization: Bearer dokkimi-bootstrap-api-token
```

Returns 200 with `"expires": "2020-01-01T00:00:00Z"` and `"expiring": true` — confirming the already-expired token persisted.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/authentik](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/authentik) — `dokkimi run` reproduces it from scratch.
