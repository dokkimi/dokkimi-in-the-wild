# Dokkimi in the Wild

Real-world [Dokkimi](https://dokkimi.com) test definitions for popular open-source projects. Each subfolder under `.dokkimi/` targets a different project and contains:

- **`shared/`** — Reusable service and database fragments
- **`definitions/`** — Test definition files
- **`REPORT.md`** — Findings and analysis
- **`docker/`**, **`init-files/`** — Supporting files (where needed)

## Projects

| Project | Domain | Stars |
|---------|--------|-------|
| [Appwrite](https://github.com/appwrite/appwrite) | Backend-as-a-Service | 59k |
| [Authentik](https://github.com/goauthentik/authentik) | Identity / SSO | 27k |
| [Cal.diy](https://github.com/calcom/cal.diy) | Scheduling | 51k |
| [Formbricks](https://github.com/formbricks/formbricks) | Surveys / Forms | 13k |
| [Hyperswitch](https://github.com/juspay/hyperswitch) | Payment Processing | 47k |
| [Lago](https://github.com/getlago/lago) | Billing / Metering | 11k |
| [Plane](https://github.com/makeplane/plane) | Project Management | 64k |

## Running

```bash
# Install Dokkimi CLI
npm install -g dokkimi

# Run a specific probe
dokkimi run .dokkimi/appwrite/definitions/01-smoke-test.yaml

# Validate definitions
dokkimi validate .dokkimi/appwrite/
```

## Learn More

- [dokkimi.com](https://dokkimi.com)
- [Dokkimi on GitHub](https://github.com/dokkimi/dokkimi)
