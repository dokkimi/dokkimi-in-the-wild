## Race condition in /api/auth/setup allows creating multiple admin users on a fresh instance

### What we observed

The initial setup endpoint (`POST /api/auth/setup`) is intended to create exactly one admin user on a fresh Cal.diy instance. However, when multiple requests arrive concurrently before any user exists, the "is this instance already set up?" check passes for all of them, and each request creates its own admin account.

**1. Concurrent requests all succeed**

We sent 5 simultaneous `POST /api/auth/setup` requests to a fresh instance, each with a different email and username. Expected at most 1 to succeed (the first to complete) and the others to receive a 400 "No setup needed" error. Instead, multiple requests returned 200 — each creating an independent admin user.

We verified at the database level that more than one user with `role = 'ADMIN'` exists after the concurrent requests complete.

**2. No unique constraint prevents it**

Because each request uses a different email address and username, there is no database-level unique constraint that would cause a conflict. The only protection is an application-level check ("is user count zero?"), which is subject to a time-of-check-to-time-of-use gap during the password hashing step between the check and the insert.

### Impact

- An attacker monitoring for new Cal.diy deployments (e.g., scanning cloud provider IP ranges) can race the legitimate admin's setup request to plant their own admin account
- The rogue admin has full access to the instance: managing all users, event types, bookings, integrations, and organization settings
- Self-hosted instances are most vulnerable during initial deployment, but any instance that is redeployed with a fresh database (staging environments, CI, disaster recovery) reopens the window
- There is no indication in the UI that additional admin accounts were created — the legitimate admin may never notice

### Steps to reproduce

**Environment:**

- Cal.diy web app (`calcom/cal.com:latest`, port 3000)
- PostgreSQL 15 (database: `calendso`)
- Redis 7
- Env: `CALCOM_TELEMETRY_DISABLED=1`, `NODE_ENV=production`

**Database setup:**

None beyond the default Prisma migrations that run on first boot. The database must have zero users in the `users` table — this is the precondition that makes the setup endpoint available.

The `/api/auth/setup` endpoint is unauthenticated by design (it is meant to be called once on a fresh instance).

**Control — single setup request:**

On a fresh instance with zero users:

```
POST /api/auth/setup HTTP/1.1
Host: calcom:3000
Content-Type: application/json

{
  "username": "admin1",
  "full_name": "Admin User One",
  "email_address": "admin1@dokkimi-test.com",
  "password": "TestPassword123!!"
}
```

Returns 200. Exactly one admin user is created. Subsequent requests to the same endpoint return 400 "No setup needed" because the user count is no longer zero.

**Bug — concurrent setup requests on a fresh instance:**

Send all 5 of the following requests simultaneously (not sequentially) to a fresh instance with zero users:

Each request is identical except for the username, full_name, and email_address fields (admin1 through admin5):

```
POST /api/auth/setup HTTP/1.1
Host: calcom:3000
Content-Type: application/json

{
  "username": "admin1",
  "full_name": "Admin User One",
  "email_address": "admin1@dokkimi-test.com",
  "password": "TestPassword123!!"
}
```

Multiple requests return 200. The race window exists because all requests check the user count before any of them complete the insert (password hashing introduces ~50ms of processing time between the check and the write).

Expected: Exactly 1 request succeeds; the others return 400.
Actual: Multiple requests succeed, each creating an admin user.

**Database verification:**

```sql
SELECT count(*)::int AS admin_count
FROM "users"
WHERE role = 'ADMIN'
```

Returns `admin_count > 1`, confirming that multiple admin accounts were created through the race window. In our tests, 2-4 of the 5 concurrent requests typically succeed depending on system timing.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/cal-diy](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/cal-diy) — `dokkimi run` reproduces it from scratch.
