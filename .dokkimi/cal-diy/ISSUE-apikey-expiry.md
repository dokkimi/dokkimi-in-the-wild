## Expired API keys accepted as valid for up to 24 hours past their expiration time

### What we observed

API keys with an `expiresAt` timestamp that has already passed are still accepted by the API v2 authentication layer. The expiry comparison appears to use day-level granularity rather than exact timestamps, meaning a key that expired at midnight today (start of day) is treated as valid throughout the entire day.

**1. Expired key authenticates successfully**

We created a user, then inserted an API key with `expiresAt` set to `CURRENT_DATE` (midnight at the start of today). We verified at the database level that the key's `expiresAt` is in the past relative to `NOW()`. We then called `GET /v2/me` using that key. Expected a 401 Unauthorized. Got 200 with the user's profile data.

**2. Mutation of stored expiration timestamp**

After the request completes, the `expiresAt` value stored on the key object has its time component zeroed to midnight. This means downstream code (audit logging, response headers, any subsequent checks within the same request) sees a mutated timestamp rather than the original expiry time.

### Impact

- API keys remain valid for up to 24 hours beyond their intended expiration, depending on what time of day the key was set to expire
- Revocation workflows that rely on setting a key's expiry to "now" or "earlier today" are ineffective until the following day
- Any logging or auditing that reads the expiry timestamp after the auth check sees a corrupted value (midnight instead of the actual time)

### Steps to reproduce

**Environment:**

- Cal.diy API v2 (`calcom/api-v2:local`, port 5555)
- Cal.diy web app (`calcom/cal.com:latest`, port 3000) — used for initial user setup
- PostgreSQL 15 (database: `calendso`)
- Redis 7
- Env: `CALCOM_TELEMETRY_DISABLED=1`, `NODE_ENV=production`

**Database setup:**

Create the initial admin user via the setup endpoint (the database starts empty after migrations):

1. A User row created by `POST /api/auth/setup` with username, email, and password
2. An API key row in the `ApiKey` table linked to user ID 1, with `hashedKey` set to the SHA-256 hex of the raw key string, and `expiresAt` set to `CURRENT_DATE` (midnight at the start of today)

The API v2 server authenticates by hashing the Bearer token value and looking up the matching `hashedKey` in the `ApiKey` table.

**Control — valid unexpired request:**

First, verify the user exists and the API v2 server is functional by checking health:

```
GET /health HTTP/1.1
Host: calcom-api:5555
```

Returns 200, confirming the API v2 server is running and connected to the database.

**Bug — expired API key accepted:**

Insert the expired key directly into the database:

```sql
INSERT INTO "ApiKey" (id, "userId", "hashedKey", "expiresAt", "createdAt")
VALUES (
  'dokkimi_test_key_01',
  1,
  encode(sha256('testkey123'::bytea), 'hex'),
  CURRENT_DATE,
  NOW()
)
```

Verify the key is expired:

```sql
SELECT id, "expiresAt", "expiresAt" < NOW() AS should_be_expired
FROM "ApiKey"
WHERE id = 'dokkimi_test_key_01'
```

Returns `should_be_expired = true`, confirming the key's expiry is in the past.

Now authenticate with the expired key:

```
GET /v2/me HTTP/1.1
Host: calcom-api:5555
Authorization: Bearer cal_testkey123
```

Returns 200 with the user profile:

```json
{
  "status": "success",
  "data": {
    "id": 1,
    "username": "testhost",
    "email": "host@dokkimi-test.com"
  }
}
```

Expected: 401 Unauthorized (the key is expired).
Actual: 200 OK (the key is accepted as valid).

**Database verification:**

```sql
SELECT id, "expiresAt", "expiresAt" < NOW() AS is_expired
FROM "ApiKey"
WHERE id = 'dokkimi_test_key_01'
```

Confirms that `expiresAt` is before the current time, yet the authentication succeeded.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/cal-diy](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/cal-diy) — `dokkimi run` reproduces it from scratch.
