## Admin API: password update falls through on empty string; session creation succeeds for blocked users

### What we observed

Two admin API endpoints have missing guard conditions that allow unexpected state to be created:

**1. Password update fall-through on empty string**

We called `PATCH /v1/users/{userId}/password` with `password: ""` via the admin API. Expected either a clean password clear (200 with consistent state) or a rejection (400). Got 200 — but the response body contained `"password": ""` alongside `"hash": "argon2"`. This indicates the endpoint sent the response prematurely (showing the password as empty) but then continued executing and hashed the empty string with Argon2 before storing it. The result is a data inconsistency: the API response says the password is empty, but the database contains an Argon2 hash of the empty string. A user whose password was "cleared" this way can still authenticate with an empty string.

**2. Session creation for blocked user**

We blocked a user via `PATCH /v1/users/{userId}/status` (set status to false), then called `POST /v1/users/{userId}/sessions` to create a session for the blocked user. Expected a 400 or 403 (user is blocked, cannot create sessions). Got **201** — a session was created. The session document exists in the database even though the user is blocked. While the session may be unusable for client-side API access (the auth middleware checks user status), the session record is still created and persisted unnecessarily.

### Impact

- The password fall-through creates an inconsistency between what the API reports and what the database stores — any system that reads the API response and caches the password state will have stale/incorrect data
- A user whose password was "emptied" via the admin API can still log in with an empty string password, which may not be the admin's intent
- Session creation for blocked users produces orphaned session documents in the database that serve no purpose and could confuse audit systems or session count reporting

### Steps to reproduce

**Environment:**

- `appwrite/appwrite:latest` (1.9.0)
- MariaDB 10.11
- Redis (no auth)
- Database worker (`worker-databases` command)
- Env vars: `_APP_OPTIONS_ABUSE=disabled`, `_APP_OPTIONS_FORCE_HTTPS=disabled`, `_APP_DOMAIN=appwrite`

**Setup:**

Bootstrap an Appwrite instance with an admin account, project, and API key with `users.read` + `users.write` scopes:

1. Register an admin account via `POST /v1/account` (project: `console`)
2. Create admin session, team, and project
3. Create an API key with scopes: `["users.read", "users.write"]`
4. Create a test user via `POST /v1/users` with a known password (e.g., `OriginalPass123!`)

**Control — normal password update:**

```
PATCH /v1/users/{userId}/password
Content-Type: application/json
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}

{
  "password": "NewValidPassword456!"
}
```

Returns 200 with the user object. The `hash` field shows `argon2` and `passwordUpdate` timestamp is updated. This confirms the endpoint works normally for non-empty passwords.

**Bug 1 — empty string password:**

```
PATCH /v1/users/{userId}/password
Content-Type: application/json
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}

{
  "password": ""
}
```

Returns **200** with response body containing both `"password": ""` and `"hash": "argon2"`. The presence of an Argon2 hash alongside an "empty" password field reveals the fall-through: the response was sent showing empty, then execution continued to hash the empty string.

**Verification — get user after empty password:**

```
GET /v1/users/{userId}
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}
```

Returns 200. The `passwordUpdate` timestamp has been updated (confirming the password write occurred), and `hash` shows `argon2` (confirming the empty string was hashed and stored).

**Bug 2 — session creation for blocked user:**

First, block the user:

```
PATCH /v1/users/{userId}/status
Content-Type: application/json
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}

{
  "status": false
}
```

Returns 200 with `"status": false`.

Then create a session for the blocked user:

```
POST /v1/users/{userId}/sessions
Content-Type: application/json
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}
```

Returns **201** with a session object including a session ID, creation timestamp, and provider details. The session was created despite the user being blocked.

**Verification — list sessions for blocked user:**

```
GET /v1/users/{userId}/sessions
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}
```

Returns 200 with `"total": 1` (or more, depending on prior test state). The session document exists in the database for a blocked user.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/appwrite](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/appwrite) — `dokkimi run` reproduces it from scratch.
