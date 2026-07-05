## _APP_OPTIONS_ROUTER_PROTECTION=disabled has no effect; PHP deprecation warning on every request

### What we observed

Two configuration/startup issues that produce unexpected behavior when deploying Appwrite with non-default env var settings:

**1. Router protection env var is ignored**

We deployed Appwrite with `_APP_OPTIONS_ROUTER_PROTECTION=disabled` and `_APP_DOMAIN=wrong-domain.example.com` (intentionally mismatched with the container hostname). According to the documentation, setting `_APP_OPTIONS_ROUTER_PROTECTION` to `disabled` should allow requests regardless of hostname mismatch. Instead, all requests returned 401 with an HTML error page stating: "Router protection does not allow accessing Appwrite over this domain." The error message itself recommends disabling `_APP_OPTIONS_ROUTER_PROTECTION` — the very thing that does not work.

We tested both `POST /v1/account` and `GET /v1/health` — both returned 401. The env var has no observable effect on request handling.

**2. PHP deprecation warning fires on every HTTP request**

During normal operations (CRUD cycle, user registration, health checks), the Appwrite server logs a PHP deprecation warning on every single request:

```
Deprecated: explode(): Passing null to parameter #2 ($string) of type string
is deprecated in /usr/src/code/app/http.php on line 117
```

This occurs because the `_APP_DOMAIN_FUNCTIONS` env var is unset by default, and `explode()` receives null instead of a string. Every API response returns the correct status code and body — the warning is invisible to API consumers and only visible in server console output.

### Impact

- Operators who follow the documented recommendation to disable router protection (e.g., for development or internal deployments) find it has no effect, forcing them to work around it by setting `_APP_DOMAIN` to match the hostname instead
- The error message recommending a fix that doesn't work wastes debugging time
- The deprecation warning on every request pollutes production logs, making it harder to spot real errors
- `explode()` on null will become a fatal TypeError in a future PHP version, making this a ticking time bomb for PHP upgrades

### Steps to reproduce

**Environment:**

- `appwrite/appwrite:latest` (1.9.0)
- MariaDB 10.11
- Redis (no auth)
- Database worker (`worker-databases` command)
- Env vars: `_APP_OPTIONS_ABUSE=disabled`, `_APP_OPTIONS_FORCE_HTTPS=disabled`, `_APP_OPTIONS_ROUTER_PROTECTION=disabled`

#### Reproducing Finding 1 (router protection):

Set `_APP_DOMAIN=wrong-domain.example.com` (any value that does not match the container's actual hostname). Set `_APP_OPTIONS_ROUTER_PROTECTION=disabled`. Do NOT set `_APP_DOMAIN_FUNCTIONS` or `_APP_CONSOLE_HOSTNAMES`.

**Control — with matching domain:**

When `_APP_DOMAIN` matches the hostname (e.g., both set to `appwrite`), requests work normally:

```
POST /v1/account
Host: appwrite
Content-Type: application/json
X-Appwrite-Project: console

{
  "userId": "unique()",
  "email": "test@example.com",
  "password": "TestPass123!",
  "name": "Test"
}
```

Returns 201 with a user object.

**Bug — with mismatched domain and protection "disabled":**

With `_APP_DOMAIN=wrong-domain.example.com` and `_APP_OPTIONS_ROUTER_PROTECTION=disabled`:

```
POST /v1/account
Host: appwrite
Content-Type: application/json
X-Appwrite-Project: console

{
  "userId": "unique()",
  "email": "test@example.com",
  "password": "TestPass123!",
  "name": "Test"
}
```

Returns **401** with an HTML body containing "Router protection does not allow accessing Appwrite over this domain."

```
GET /v1/health
Host: appwrite
X-Appwrite-Project: console
```

Also returns **401** with the same error.

#### Reproducing Finding 2 (deprecation warning):

Deploy Appwrite with default env vars (do NOT set `_APP_DOMAIN_FUNCTIONS`). Set `_APP_DOMAIN` to match the hostname so router protection doesn't interfere. Make any API request — for example, register an admin account, create a project, create a document. After a few requests, inspect the Appwrite container's stdout/stderr logs.

**Expected:** No deprecation warnings during normal operations.

**Actual:** Every request produces:
```
Deprecated: explode(): Passing null to parameter #2 ($string) of type string
is deprecated in /usr/src/code/app/http.php on line 117
```

A standard CRUD cycle of 14 API calls produces 10+ deprecation log entries.

### Reproducing with Dokkimi

[Dokkimi](https://dokkimi.com) is a testing tool that stands up isolated Docker environments from declarative YAML definitions — services, databases, seed data, test steps, and assertions all in one file. The definition for this bug is in [dokkimi/dokkimi-in-the-wild/.dokkimi/appwrite](https://github.com/dokkimi/dokkimi-in-the-wild/tree/main/.dokkimi/appwrite) — `dokkimi run` reproduces it from scratch.
