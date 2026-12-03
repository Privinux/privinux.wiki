# Host Integration (PAM / NSS) & Deployment

## Linux Host Integration (`pam/` & `nss/`)
Privinux's core differentiator is authenticating Linux hosts directly against Privinux identity, roles, and SSH certificates.

| Component | File | Current State | Open Tracking |
| --- | --- | --- | --- |
| **PAM Module** | `pam/privinux_pam.c` | Non-functional prototype: targets old `http://localhost:8080/login`, omits `Content-Type`, `snprintf` JSON injection hazard, checks `strstr("token")` instead of HTTP status, missing `pam_sm_acct_mgmt` & Makefile | [#24](https://github.com/Privinux/privinux/issues/24) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886631) · `Backlog`) |
| **NSS Module** | `nss/privinux_nss.c` | Stub: `getpwnam_r`, `getpwuid_r`, `getgrnam_r`, `getgrgid_r` all return `NSS_STATUS_NOTFOUND`; `User`/`Role` models lack POSIX UID/GID/home/shell | [#25](https://github.com/Privinux/privinux/issues/25) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886691) · `Backlog`) |
| **OpenSSH CA Trust** | — | No `GET /api/ssh-ca`, no `TrustedUserCAKeys` / `AuthorizedPrincipalsFile` verification yet | [#12](https://github.com/Privinux/privinux/issues/12) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884739) · `To Do`), [#14](https://github.com/Privinux/privinux/issues/14) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885061) · `To Do`) |
| **Directory Federation** | — | OpenLDAP connector is planned (`PRODUCT.md` / landing status table) and not yet implemented | [#26](https://github.com/Privinux/privinux/issues/26) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886872) · `Backlog`) |

## Containers, Compose & Kubernetes

| Artifact | Current State | Target / Action | Tracking |
| --- | --- | --- | --- |
| Root `Dockerfile` | Obsolete `golang:1.21`, single container, runs as root | Upgrade to Go `1.26+`, non-root runtime, API-only | [#18](https://github.com/Privinux/privinux/issues/18) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885803) · `To Do`) |
| `frontend/Dockerfile` | Missing | Node build stage + static server (`frontend/build/client`) reverse-proxying `/api/*` | [#18](https://github.com/Privinux/privinux/issues/18) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885803) · `To Do`) |
| `compose.yaml` | Missing | 3 services: `frontend`, `backend`, `postgres` with healthchecks | [#18](https://github.com/Privinux/privinux/issues/18) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885803) · `To Do`) |
| `k8s/deployment.yaml` | Single replica, `latest` tag, plaintext `DATABASE_URL`, no probes/Ingress/Helm | Split frontend/backend, Secrets, probes, TLS Ingress, Helm chart | [#22](https://github.com/Privinux/privinux/issues/22) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886313) · `Backlog`) |
| `.github/workflows/ci.yml` | `go test ./...` on Go `1.21` only | Go `1.26+`, `vet`, frontend build, `govulncheck`, `npm audit` | [#19](https://github.com/Privinux/privinux/issues/19) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885903) · `To Do`) |
