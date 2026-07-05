## Admin session deletion endpoint does not verify session belongs to the specified user (IDOR)

### What we observed

The admin `DELETE /v1/users/{userId}/sessions/{sessionId}` endpoint allows deleting any session by providing any valid user ID in the URL, regardless of whether the session actually belongs to that user. The endpoint fetches the user and the session independently and deletes the session without verifying ownership.

**1. Cross-user session deletion**

We created two users (A and B) and a session for user A. We then called `DELETE /v1/users/{userBId}/sessions/{sessionAId}` — specifying user B's ID in the URL but user A's session ID. Expected a 404 or 403 (session does not belong to this user). Got 204 — user A's session was deleted. Listing user A's sessions afterward confirmed the count dropped from 1 to 0.

**2. Repeated with a second session**

We created another session for user A and repeated the same cross-user deletion. Again returned 204, and user A's session count dropped to 0. This confirms the behavior is consistent, not a race condition.

### Impact

- Any admin API key holder can delete any user's session by specifying a different user's ID in the URL, bypassing per-user boundaries
- The audit trail records the wrong user ID for the deletion — the URL's user ID is logged rather than the session's actual owner
- In multi-tenant platforms where admin keys are scoped or delegated, this breaks the assumption that operations on `/users/{userId}/...` only affect that user's resources

### Steps to reproduce

**Environment:**

- `appwrite/appwrite:latest` (1.9.0)
- MariaDB 10.11
- Redis (no auth)
- Database worker (`worker-databases` command)
- Env vars: `_APP_OPTIONS_ABUSE=disabled`, `_APP_OPTIONS_FORCE_HTTPS=disabled`, `_APP_DOMAIN=appwrite`

**Setup:**

Bootstrap the Appwrite instance with an admin account, a project, and an API key with `users.read` + `users.write` scopes:

1. Register an admin account via `POST /v1/account` (project: `console`)
2. Create an admin session via `POST /v1/account/sessions/email`
3. Create a team via `POST /v1/teams`
4. Create a project via `POST /v1/projects` linked to the team
5. Create an API key via `POST /v1/projects/{projectId}/keys` with scopes `["users.read", "users.write"]`

Then create two users:

6. `POST /v1/users` with API key auth — create user A (email: `usera@example.com`)
7. `POST /v1/users` with API key auth — create user B (email: `userb@example.com`)

**Control — create and list sessions normally:**

Create a session for user A via the admin API:

```
POST /v1/users/{userAId}/sessions
Content-Type: application/json
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}
```

Returns 201 with a session object. Extract the session ID. Then verify it exists:

```
GET /v1/users/{userAId}/sessions
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}
```

Returns 200 with `"total": 1`. This confirms the session was created and belongs to user A.

**Bug — delete user A's session via user B's endpoint:**

```
DELETE /v1/users/{userBId}/sessions/{sessionAId}
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}
```

Returns **204**. The session belonged to user A, but was deleted through user B's URL path.

**Verification — confirm user A's session is gone:**

```
GET /v1/users/{userAId}/sessions
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}
```

Returns 200 with `"total": 0`. User A's session has been deleted despite the request targeting user B.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/appwrite](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/appwrite) — `dokkimi run` reproduces it from scratch.
