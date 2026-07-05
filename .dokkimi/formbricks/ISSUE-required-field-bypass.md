## Server-side required field validation bypassed when fields omitted from response data

### What we observed

When submitting survey responses via the client API, required field validation only runs on fields that are *included* in the request. If a required field is omitted from the `data` object entirely, the server accepts the response without error. We found two ways this plays out:

**1. Empty submission accepted as complete**

We created a survey with two required openText questions, then submitted `{ finished: true, data: {} }` via `POST /api/v1/client/{workspaceId}/responses`. Expected a 400 or 422. Got 200 — the response was stored in the database as a valid finished response with zero answers.

**2. Partial submission finalized via PUT**

We submitted a partial response answering only question 1 (`finished: false`), then updated it via PUT with `finished: true` and no answer for question 2. Expected rejection for missing required fields. Got 200 — the response was marked finished in the database with only 1 of 2 required fields answered.

### Impact

- Survey responses marked "finished" can contain zero answers — analytics, quotas, follow-up triggers, and webhooks all treat them as valid completions
- The client SDK validates required fields correctly, which gives a false sense of security since the server doesn't enforce the same rules

### Steps to reproduce

**Environment:**

- Formbricks (`ghcr.io/formbricks/formbricks:latest`)
- PostgreSQL 16 with pgvector extension
- Valkey (Redis-compatible)
- Env vars: `EMAIL_VERIFICATION_DISABLED=1`, `PASSWORD_RESET_DISABLED=1`, `RATE_LIMITING_DISABLED=1`, `TELEMETRY_DISABLED=1`, `E2E_TESTING=1`

**Database setup:**

Seed PostgreSQL with the minimum data needed to hit the client response endpoint:

1. A User row (any valid ID, name, email, hashed password)
2. An Organization row
3. A Membership row linking the user to the org with role `owner`
4. A Workspace row linked to the organization
5. A Survey row linked to the workspace with:
   - `status: 'inProgress'`
   - `type: 'link'`
   - `questions` JSON containing two elements, both with `"required": true` and `"type": "openText"`

No API key is needed — the client response endpoint is unauthenticated (keyed by workspace ID).

**Control — valid submission:**

```
POST /api/v1/client/{workspaceId}/responses
Content-Type: application/json

{
  "surveyId": "{surveyId}",
  "finished": true,
  "data": {
    "{question1Id}": "Alice",
    "{question2Id}": "alice@example.com"
  }
}
```

Returns 200 with a response ID. This confirms the endpoint works and the survey is set up correctly.

**Bug 1 — empty data, marked finished:**

```
POST /api/v1/client/{workspaceId}/responses
Content-Type: application/json

{
  "surveyId": "{surveyId}",
  "finished": true,
  "data": {}
}
```

Returns 200 with a response ID. Both required fields are omitted — no validation error.

**Bug 2 — partial data, finished via PUT:**

First, create a partial response with only one required field answered:

```
POST /api/v1/client/{workspaceId}/responses
Content-Type: application/json

{
  "surveyId": "{surveyId}",
  "finished": false,
  "data": {
    "{question1Id}": "Bob"
  }
}
```

Returns 200. Extract the response ID. Then finalize it without the second required field:

```
PUT /api/v1/client/{workspaceId}/responses/{responseId}
Content-Type: application/json

{
  "finished": true,
  "data": {}
}
```

Returns 200. The response is now marked finished with only 1 of 2 required fields.

**Database verification:**

```sql
SELECT id, finished, data
FROM "Response"
WHERE "surveyId" = '{surveyId}'
ORDER BY created_at;
```

All three responses (control + bug 1 + bug 2) are stored with `finished = true`. The bug 1 row has empty data. The bug 2 row has only the first question's answer.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/formbricks](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/formbricks) — `dokkimi run` reproduces it from scratch.
