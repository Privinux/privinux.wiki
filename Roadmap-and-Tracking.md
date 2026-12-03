# Roadmap & Tracking Matrix

All **26 issues** map **1:1** to cards on **[Privinux Roadmap](https://github.com/orgs/Privinux/projects/1/views/1)** across four columns: `Backlog`, `To Do`, `In Progress`, and `Done`, plus **[Milestones](https://github.com/Privinux/privinux/milestones)** `M0`–`M5`.

- **Board View (Columns):** https://github.com/orgs/Privinux/projects/1/views/1
- **Table View (Milestones & Priority):** https://github.com/orgs/Privinux/projects/1/views/2
- **Issues List:** https://github.com/Privinux/privinux/issues

## Column Counts
- **Done:** 5 issues (`M0`)
- **In Progress:** 2 issues (`M4`)
- **To Do:** 12 issues (`M1`, `M2`, `M3`, `M4`)
- **Backlog:** 7 issues (`M2`, `M4`, `M5`)

## Complete 1:1 Correlation Table

| Issue | Title | Board Column | Priority | Area | Milestone | Project Card |
| --- | --- | --- | --- | --- | --- | --- |
| [#1](https://github.com/Privinux/privinux/issues/1) | Remediate all 19 Dependabot vulnerabilities (Go modules & Python skill requirements) | `Done` | `P0` | Security | [M0](https://github.com/Privinux/privinux/milestone/1) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883056) |
| [#2](https://github.com/Privinux/privinux/issues/2) | Set up UI/UX Pro Max, Impeccable design tooling, and architecture specs | `Done` | `P1` | Docs & Design | [M0](https://github.com/Privinux/privinux/milestone/1) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883167) |
| [#3](https://github.com/Privinux/privinux/issues/3) | Restore green Go build, portable UUIDs, Postgres default, and pure-Go test suite | `Done` | `P0` | Backend | [M0](https://github.com/Privinux/privinux/milestone/1) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883392) |
| [#4](https://github.com/Privinux/privinux/issues/4) | Build JSON API endpoints for SPA and remove legacy Go HTML UI | `Done` | `P0` | Backend | [M0](https://github.com/Privinux/privinux/milestone/1) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883481) |
| [#5](https://github.com/Privinux/privinux/issues/5) | Implement React 19 + TypeScript + Vite + Base UI frontend console & landing page | `Done` | `P0` | Frontend | [M0](https://github.com/Privinux/privinux/milestone/1) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883769) |
| [#6](https://github.com/Privinux/privinux/issues/6) | Resolve experimental Oracle Autonomous DB support (`pkg/db/oracle.go`) | `In Progress` | `P2` | Backend | [M4](https://github.com/Privinux/privinux/milestone/5) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883905) |
| [#7](https://github.com/Privinux/privinux/issues/7) | Align repo docs (`PRODUCT.md`, `docs/PROJECT_STATUS.md`, `.github/copilot-instructions.md`) with redesigned stack | `In Progress` | `P1` | Docs & Design | [M4](https://github.com/Privinux/privinux/milestone/5) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883986) |
| [#8](https://github.com/Privinux/privinux/issues/8) | Externalize JWT signing secret and remove hard-coded `your-secret-key` | `To Do` | `P0` | Security | [M1](https://github.com/Privinux/privinux/milestone/2) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884187) |
| [#9](https://github.com/Privinux/privinux/issues/9) | Enforce RBAC in `middleware.RequireAdmin` and protect role endpoints | `To Do` | `P0` | Security | [M1](https://github.com/Privinux/privinux/milestone/2) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884257) |
| [#10](https://github.com/Privinux/privinux/issues/10) | Add server-side JWT revocation on logout and SPA session-expiry handling | `To Do` | `P1` | Security | [M1](https://github.com/Privinux/privinux/milestone/2) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884464) |
| [#11](https://github.com/Privinux/privinux/issues/11) | Purge `cookies.txt` & binary from git history and add authentication rate limiting | `To Do` | `P1` | Security | [M1](https://github.com/Privinux/privinux/milestone/2) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884645) |
| [#12](https://github.com/Privinux/privinux/issues/12) | Persist SSH CA key across restarts and expose `GET /api/ssh-ca` public key endpoint | `To Do` | `P1` | SSH CA | [M3](https://github.com/Privinux/privinux/milestone/4) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884739) |
| [#13](https://github.com/Privinux/privinux/issues/13) | Add SSH cert serials, OpenSSH extensions, role principals, TTL config, and audit logging | `To Do` | `P1` | SSH CA | [M3](https://github.com/Privinux/privinux/milestone/4) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884887) |
| [#14](https://github.com/Privinux/privinux/issues/14) | Verify end-to-end SSH CA login against OpenSSH `sshd` and document host setup | `To Do` | `P1` | SSH CA | [M3](https://github.com/Privinux/privinux/milestone/4) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885061) |
| [#15](https://github.com/Privinux/privinux/issues/15) | Persist TOTP MFA secret on `User`, require auth on verify, enforce at login, and add recovery codes | `To Do` | `P1` | Security | [M2](https://github.com/Privinux/privinux/milestone/3) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885203) |
| [#16](https://github.com/Privinux/privinux/issues/16) | Add missing IAM APIs (`GET /api/roles`, user edit/role assignment, `/api/activity`, password change) and wire React UI | `To Do` | `P1` | Backend | [M2](https://github.com/Privinux/privinux/milestone/3) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885446) |
| [#17](https://github.com/Privinux/privinux/issues/17) | Implement `privinux admin create-user` CLI and unify environment configuration | `To Do` | `P1` | Backend | [M2](https://github.com/Privinux/privinux/milestone/3) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885622) |
| [#18](https://github.com/Privinux/privinux/issues/18) | Build two-container Dockerfiles (`frontend/` & backend) and `compose.yaml` | `To Do` | `P1` | Infra & CI | [M4](https://github.com/Privinux/privinux/milestone/5) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885803) |
| [#19](https://github.com/Privinux/privinux/issues/19) | Upgrade GitHub Actions CI (`Go 1.26+`, `go vet`, frontend typecheck/build, `govulncheck`, `npm audit`) | `To Do` | `P1` | Infra & CI | [M4](https://github.com/Privinux/privinux/milestone/5) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885903) |
| [#20](https://github.com/Privinux/privinux/issues/20) | Enforce RBAC `Policy.Rules`, expand audit events, and add strict input validation / 409 conflict handling | `Backlog` | `P2` | Backend | [M2](https://github.com/Privinux/privinux/milestone/3) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885959) |
| [#21](https://github.com/Privinux/privinux/issues/21) | Commit E2E test suite in repo and cover dark theme, tablet layout, and valid TOTP verification | `Backlog` | `P1` | Frontend | [M4](https://github.com/Privinux/privinux/milestone/5) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886238) |
| [#22](https://github.com/Privinux/privinux/issues/22) | Harden Kubernetes manifests and deliver Helm chart | `Backlog` | `P2` | Infra & CI | [M4](https://github.com/Privinux/privinux/milestone/5) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886313) |
| [#23](https://github.com/Privinux/privinux/issues/23) | Add versioned DB migrations, OpenAPI 3.1 spec, structured logging, and `/healthz` metrics | `Backlog` | `P2` | Backend | [M4](https://github.com/Privinux/privinux/milestone/5) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886539) |
| [#24](https://github.com/Privinux/privinux/issues/24) | Harden and complete Linux PAM module (`pam/privinux_pam.c`) | `Backlog` | `P2` | Host / PAM & NSS | [M5](https://github.com/Privinux/privinux/milestone/6) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886631) |
| [#25](https://github.com/Privinux/privinux/issues/25) | Implement Linux NSS module (`nss/privinux_nss.c`) and POSIX attributes on `User`/`Role` | `Backlog` | `P2` | Host / PAM & NSS | [M5](https://github.com/Privinux/privinux/milestone/6) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886691) |
| [#26](https://github.com/Privinux/privinux/issues/26) | Add OpenLDAP and external directory connector / identity sync | `Backlog` | `P2` | Host / PAM & NSS | [M5](https://github.com/Privinux/privinux/milestone/6) | [Board card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886872) |

## Milestones

1. **[M0: Foundation & UI Migration](https://github.com/Privinux/privinux/milestone/1)** *(Closed)* — Baseline fixes, Dependabot cleanup, UI/UX design specs, JSON APIs, legacy UI removal, React console.
2. **[M1: Security Hardening](https://github.com/Privinux/privinux/milestone/2)** — Externalize JWT key, enforce `RequireAdmin`, server-side logout revocation, auth rate limiting, git secret purge.
3. **[M2: Core IAM, MFA & Console Gaps](https://github.com/Privinux/privinux/milestone/3)** — Persistent & enforced MFA, roles/users/activity/password APIs & UI, admin CLI, policy rules & audit expansion.
4. **[M3: SSH CA End-to-End](https://github.com/Privinux/privinux/milestone/4)** — Persistent CA key, `GET /api/ssh-ca`, serials/extensions/principals/TTL/audit, real `sshd` verification.
5. **[M4: Containers, CI, Testing & Docs](https://github.com/Privinux/privinux/milestone/5)** — Two-container Dockerfiles & `compose.yaml`, CI + `govulncheck`, E2E promotion + dark mode, K8s/Helm, OpenAPI/migrations, Oracle & docs sync.
6. **[M5: Linux Host Integration & Directory Sync](https://github.com/Privinux/privinux/milestone/6)** — Functional PAM & NSS C modules, POSIX attributes, OpenLDAP federation.
