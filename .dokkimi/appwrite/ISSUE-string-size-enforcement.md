## String attribute size enforcement is inconsistent — small sizes validated, larger sizes (4096) are not

### What we observed

When creating string attributes with a `size` limit and then inserting documents with content exceeding that limit, Appwrite correctly rejects oversized content for small sizes (128, 256) but accepts oversized content for larger sizes (4096). All three attributes were created in the same collection, same database, using the same API key and the same request pattern — the only difference is the configured size.

**1. Size 128 — correctly enforced**

Created a string attribute with `size: 128`. Inserted a document with 150 characters in that field. Got 400 — correctly rejected.

**2. Size 256 — correctly enforced**

Created a string attribute with `size: 256`. Inserted a document with 300 characters in that field. Got 400 — correctly rejected.

**3. Size 4096 — not enforced**

Created a string attribute with `size: 4096`. Inserted a document with 5000 characters in that field. Expected 400. Got **201** — the oversized content was accepted and stored.

### Impact

- Applications relying on Appwrite's size enforcement for large text fields (e.g., descriptions, bios, content fields) have no server-side validation — only the database engine's column limit protects against oversized data
- Depending on MariaDB's `sql_mode`, oversized content may be silently truncated (data loss) or produce an opaque 500 error that is difficult to debug
- The inconsistency makes it impossible to predict which size limits will actually be enforced, undermining trust in the validation layer

### Steps to reproduce

**Environment:**

- `appwrite/appwrite:latest` (1.9.0)
- MariaDB 10.11
- Redis (no auth)
- Database worker (`worker-databases` command)
- Env vars: `_APP_OPTIONS_ABUSE=disabled`, `_APP_OPTIONS_FORCE_HTTPS=disabled`, `_APP_DOMAIN=appwrite`

**Setup:**

Bootstrap an Appwrite instance with an admin account, project, and API key with database scopes:

1. Register an admin account via `POST /v1/account` (project: `console`)
2. Create admin session, team, and project
3. Create an API key with scopes: `databases.read`, `databases.write`, `collections.read`, `collections.write`, `documents.read`, `documents.write`
4. Create a database via `POST /v1/databases`
5. Create a collection with open permissions (`read("any")`, `create("any")`, `update("any")`, `delete("any")`)
6. Create three string attributes in the same collection:
   - `key: small`, `size: 128`, `required: false`
   - `key: medium`, `size: 256`, `required: false`
   - `key: large`, `size: 4096`, `required: false`
7. Wait for the database worker to process attributes (they transition from `processing` to `available`)

**Control — content within limits:**

```
POST /v1/databases/{dbId}/collections/{collectionId}/documents
Content-Type: application/json
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}

{
  "documentId": "unique()",
  "data": {
    "small": "short text",
    "medium": "medium length text here",
    "large": "some content for the large field"
  }
}
```

Returns 201. All three fields accept content within their limits.

**Bug trigger 1 — exceed size 128 (correctly rejected):**

```
POST /v1/databases/{dbId}/collections/{collectionId}/documents
Content-Type: application/json
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}

{
  "documentId": "unique()",
  "data": {
    "small": "aaa...aaa (150 characters)"
  }
}
```

Returns **400** — correctly rejected.

**Bug trigger 2 — exceed size 256 (correctly rejected):**

```
POST /v1/databases/{dbId}/collections/{collectionId}/documents
Content-Type: application/json
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}

{
  "documentId": "unique()",
  "data": {
    "medium": "aaa...aaa (300 characters)"
  }
}
```

Returns **400** — correctly rejected.

**Bug trigger 3 — exceed size 4096 (incorrectly accepted):**

```
POST /v1/databases/{dbId}/collections/{collectionId}/documents
Content-Type: application/json
X-Appwrite-Project: {projectId}
X-Appwrite-Key: {apiKey}

{
  "documentId": "unique()",
  "data": {
    "large": "aaa...aaa (5000 characters)"
  }
}
```

Returns **201** — accepted despite exceeding the configured size by 904 characters.

**Verification:**

Listing documents in the collection confirms the oversized document was persisted. The `large` field contains the full 5000-character string.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/appwrite](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/appwrite) — `dokkimi run` reproduces it from scratch.
