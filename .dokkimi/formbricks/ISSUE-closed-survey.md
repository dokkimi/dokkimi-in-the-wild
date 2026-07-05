## Closed survey still accepts response updates via PUT

### What we observed

The POST endpoint correctly rejects new responses when a survey is closed (`status: 'completed'`) — returns 403. But the PUT endpoint for updating an existing response doesn't check the survey's status at all. It only checks whether the response itself is already finished.

This means a partial response created while a survey was open can be updated and marked `finished: true` after the survey is closed.

We verified this at the database level: after the PUT returned 200, the Response row has `finished = true` while its associated Survey row has `status = 'completed'`.

### Impact

- Survey owners close a survey expecting no more data, but existing partial responses can still be modified and finalized
- Quota evaluation still runs on these late finishes, potentially consuming quota after a survey is closed
- Survey analytics show finished responses with timestamps after the survey closed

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
   - `questions` JSON containing at least one element with `"required": true` and `"type": "openText"`

No API key is needed — the client response endpoint is unauthenticated (keyed by workspace ID).

**Control — new response correctly rejected on closed survey:**

First, close the survey by updating its status directly in the database:

```sql
UPDATE "Survey"
SET status = 'completed'
WHERE id = '{surveyId}';
```

Then attempt to create a new response:

```
POST /api/v1/client/{workspaceId}/responses
Content-Type: application/json

{
  "surveyId": "{surveyId}",
  "finished": true,
  "data": {
    "{questionId}": "This should be rejected"
  }
}
```

Returns 403. This confirms the POST endpoint correctly enforces survey status — no new responses are accepted on a closed survey.

**Bug — partial response finalized via PUT after survey closed:**

Step 1 — Create a partial response while the survey is still open (status `inProgress`):

```
POST /api/v1/client/{workspaceId}/responses
Content-Type: application/json

{
  "surveyId": "{surveyId}",
  "finished": false,
  "data": {
    "{questionId}": "Started while open"
  }
}
```

Returns 200 with a response ID. Extract the `responseId`.

Step 2 — Close the survey:

```sql
UPDATE "Survey"
SET status = 'completed'
WHERE id = '{surveyId}';
```

Step 3 — Finalize the partial response via PUT after the survey is closed:

```
PUT /api/v1/client/{workspaceId}/responses/{responseId}
Content-Type: application/json

{
  "finished": true,
  "data": {
    "{questionId}": "Finalized after close"
  }
}
```

Returns **200**. The response is now marked finished on a closed survey. Expected: 403, consistent with how POST handles closed surveys.

**Database verification:**

```sql
SELECT r.id, r.finished, r.data, s.status AS survey_status
FROM "Response" r
JOIN "Survey" s ON r."surveyId" = s.id
WHERE r.id = '{responseId}';
```

Returns `finished = true` alongside `survey_status = 'completed'`. The response was finalized after the survey closed — a state that POST correctly prevents but PUT does not.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/formbricks](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/formbricks) — `dokkimi run` reproduces it from scratch.
