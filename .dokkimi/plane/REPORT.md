# Plane Bug Hunt Report

**Target:** [makeplane/plane](https://github.com/makeplane/plane) (~35k stars, open-source project management)
**Version:** `makeplane/plane-backend:stable`
**Stack:** Plane API + PostgreSQL 15.7 + Valkey 7.2.11 + RabbitMQ 3.13.6 + MinIO
**Tested with:** Dokkimi (5-container stack)
**Date:** 2026-07-06

## What is Plane?

Plane is an open-source project management tool (alternative to Jira, Linear, Asana). It manages workspaces, projects, issues, cycles (sprints), modules, and workflow states. The backend is a Django REST Framework application with a PostgreSQL database, Valkey for caching, RabbitMQ for async tasks, and MinIO for object storage.

## What we did

Deployed Plane's backend service against its full dependency stack and ran 3 Dokkimi test definitions (36 total test steps) targeting authorization and state machine enforcement. Each definition bootstraps a fresh Plane instance (admin sign-up, workspace creation, project setup) and includes control steps proving that related protections work before demonstrating the bypass.

## Summary

All three bugs are authorization and state integrity issues — Plane checks permissions on some operations but not others within the same resource, and enforces immutability with a guard that can be bypassed by including the one allowed field alongside the disallowed ones.

1. **Completed cycles can be edited by including `sort_order` in the payload.** The cycle update endpoint locks completed cycles so only `sort_order` can change. But if `sort_order` is included alongside other fields (name, description, dates), the guard passes and all fields are updated. A PATCH with just `{"name": "new"}` is correctly rejected with 400, but `{"sort_order": 1, "name": "new"}` returns 200.

2. **Project guests can modify workflow states.** Creating, deleting, and marking a state as default all require the ADMIN role. But updating a state (rename, change color, change group) allows ADMIN, MEMBER, and GUEST. A guest can rename "Backlog" or reclassify it as "completed," corrupting cycle analytics for the entire project.

3. **Any workspace member can publish another user's private draft.** Draft issues are personal — list and detail endpoints filter by `created_by`. But the draft-to-issue endpoint doesn't check ownership. Any member who knows (or guesses) a draft's UUID can convert it to a real issue, permanently deleting the original draft.

The common thread: **inconsistent permission enforcement across operations on the same resource.** Each resource has some operations properly locked down, which makes the gaps in adjacent operations more surprising.

## Findings

### F-01: Completed cycle guard bypassed by including `sort_order`

|              |                                                                    |
| ------------ | ------------------------------------------------------------------ |
| **Endpoint** | `PATCH /api/v1/workspaces/{slug}/projects/{pid}/cycles/{cid}/`     |
| **Severity** | Medium                                                             |
| **Input**    | `{"sort_order": 1, "name": "HIJACKED", "description": "HIJACKED"}` |
| **Response** | 200 — name and description updated on completed cycle              |

The cycle update endpoint checks if the cycle is completed (end_date in the past) and, if so, intends to restrict edits to `sort_order` only. A PATCH with `{"name": "new"}` is correctly rejected with 400 ("The Cycle has already been completed so it cannot be edited"). But including `sort_order` in the payload bypasses the guard — the unfiltered payload reaches the serializer.

**Control verified:** sort_order-only edit returns 200 (correct). Name-only edit returns 400 (correct). Combined payload returns 200 (bug).

**Database verified:** `SELECT name, description FROM cycles WHERE id = '{cycle_id}'` confirms both fields overwritten.

**Reproduce:** `dokkimi run .dokkimi/plane/definitions/01-completed-cycle-bypass.yaml`

### F-02: Guest role can modify workflow states

|              |                                                                       |
| ------------ | --------------------------------------------------------------------- |
| **Endpoint** | `PATCH /api/workspaces/{slug}/projects/{pid}/states/{sid}/`           |
| **Severity** | Medium                                                                |
| **Input**    | `{"name": "GUEST-MODIFIED-STATE"}` and `{"group": "completed"}`       |
| **Response** | Both return 200 from a GUEST user                                     |

Workflow states control the issue lifecycle (Backlog → Todo → In Progress → Done → Cancelled). State creation, deletion, and mark-as-default all require ADMIN. But the `partial_update` action allows ADMIN + MEMBER + GUEST, letting a guest rename states or change their group classification.

A guest changing a state's group from `backlog` to `completed` would cause every issue in that state to count as "done" in cycle analytics and progress dashboards.

**Controls verified:** Guest can list states (200, read access works). Guest cannot create states (403, ADMIN required). Guest can PATCH states (200, bug).

**Database verified:** `SELECT name, "group" FROM states WHERE id = '{state_id}'` confirms name overwritten to `GUEST-MODIFIED-STATE` and group changed to `completed`.

**Reproduce:** `dokkimi run .dokkimi/plane/definitions/02-guest-state-modification.yaml`

### F-03: Any workspace member can publish another user's private draft

|              |                                                                 |
| ------------ | --------------------------------------------------------------- |
| **Endpoint** | `POST /api/workspaces/{slug}/draft-to-issue/{draft_id}/`       |
| **Severity** | High                                                            |
| **Input**    | Draft ID belonging to User A, request sent by User B (member)   |
| **Response** | 201 — draft published as issue, original draft deleted          |

Draft issues are personal — the list endpoint filters by `created_by`, so users only see their own drafts. But `create_draft_to_issue` does not verify ownership. Any workspace member who knows a draft's UUID can convert it to a real issue. The draft is permanently deleted as part of the operation — the original author loses their work-in-progress with no audit trail.

**Controls verified:** User B's draft listing returns empty results (User A's draft correctly hidden). User B publishing User A's draft returns 201 (bug).

**Database verified:** Draft record deleted (`SELECT count(*) FROM draft_issues WHERE id = '{draft_id}' AND deleted_at IS NULL` returns 0). Issue created with original content.

**Reproduce:** `dokkimi run .dokkimi/plane/definitions/03-draft-ownership.yaml`

## Well-Handled Cases

These related protections were tested and work correctly:

| Test                                    | Expected | Actual                                          | Verdict |
| --------------------------------------- | -------- | ----------------------------------------------- | ------- |
| Guest lists project states              | 200      | 200 with state list                             | Correct |
| Guest creates a new state               | 403      | 403 — ADMIN required                            | Correct |
| Sort-order-only edit on completed cycle | 200      | 200 — correctly allowed                         | Correct |
| Name-only edit on completed cycle       | 400      | 400 — "Cycle has already been completed"        | Correct |
| Draft listing filtered by owner         | 200      | 200 with empty results (other user's draft hidden) | Correct |

## Permission Enforcement Summary

Each finding involves a resource where some operations are properly restricted but adjacent operations are not:

| Resource        | Protected operations                  | Unprotected operation                          |
| --------------- | ------------------------------------- | ---------------------------------------------- |
| Workflow states | create, delete, mark_as_default (ADMIN) | partial_update (ADMIN + MEMBER + **GUEST**)  |
| Completed cycles | name-only edit (400)                 | name + sort_order edit (200, bypass)           |
| Draft issues    | list, retrieve (filtered by owner)    | draft-to-issue (no ownership check)            |

## Test Definitions

| Definition                             | Steps | Result | What it tests                                                     |
| -------------------------------------- | ----- | ------ | ----------------------------------------------------------------- |
| `01-completed-cycle-bypass.yaml`       | 10    | PASS   | Completed cycle immutability bypass via sort_order inclusion       |
| `02-guest-state-modification.yaml`     | 13    | PASS   | Guest role modifying workflow states (name and group)              |
| `03-draft-ownership.yaml`              | 13    | PASS   | Cross-user draft publishing without ownership check               |

3 definitions, 36 total test steps. All pass — each definition includes control steps proving the guard works for related operations before demonstrating the bypass.

## How to Reproduce

```bash
# Run all Plane tests
dokkimi run .dokkimi/plane/definitions/

# Or run individually
dokkimi run .dokkimi/plane/definitions/01-completed-cycle-bypass.yaml
dokkimi run .dokkimi/plane/definitions/02-guest-state-modification.yaml
dokkimi run .dokkimi/plane/definitions/03-draft-ownership.yaml
```

Each definition bootstraps a full Plane instance from scratch — no external state or pre-existing data required.
