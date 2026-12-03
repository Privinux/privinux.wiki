# Security Posture & Dependabot Remediation

Privinux is an identity and privileged-access security tool: **zero tolerance for moderate or higher dependency vulnerabilities**, and full transparency on remaining application security gaps.

## 1. Dependabot Remediation Status: **0 Open Alerts**

Previously, GitHub reported **19 Dependabot vulnerabilities** on `main` (**9 critical, 3 high, 6 moderate, 1 low**). All 19 have been remediated and verified as `fixed` in commits `67cbb8e` and `6b0ae55`.

- **GitHub Dependabot API (`state=open`):** **0** (0 critical, 0 high, 0 moderate, 0 low)
- **GitHub Dependabot API (`state=fixed`):** **19**
- **`govulncheck -show verbose ./...`:** `No vulnerabilities found.` (exit 0)
- **`npm audit` (`frontend/`):** `found 0 vulnerabilities`

### Fixed Dependencies
| Ecosystem | Package | Previous | Patched / Current | Fixed Alerts Covered |
| --- | --- | --- | --- | --- |
| Go (`go.mod`) | `golang.org/x/crypto` | `v0.48.0` | `v0.59.0` | Alerts #7–#19 (SSH/channel DoS, key/cert constraint & `@revoked` bypasses, FIDO/U2F, panics) |
| Go (`go.mod`) | `github.com/jackc/pgx/v5` | `v5.6.0` | `v5.13.0` | Alerts #2, #3, #5 (memory-safety criticals, SQL placeholder confusion) |
| Go (`go.mod`) | `golang.org/x/net` | `v0.51.0` | `v0.63.0` | Alert #6 (HTML parser DoS) |
| Go (`go.mod`) | `github.com/quic-go/quic-go` | `v0.59.0` | `v0.66.0` | Alert #4 (HTTP/3 QPACK memory exhaustion) |
| Go (`go.mod`) | `github.com/golang-jwt/jwt/v5` | `v5.2.0` | `v5.4.0` | Alert #1 (header parsing memory exhaustion) |
| Go (`go.mod`) | `golang.org/x/text`, `x/sys` | `v0.34.0`, `v0.41.0` | `v0.44.0`, `v0.50.0` | `govulncheck` symbol/package advisories |
| PyPI (skill reqs) | `pytest` | `>=7.4.0 / 8.0.0` | `>=9.0.3` | `GHSA-6w46-j5rx-g56g` / `CVE-2025-71176` |

Tracked in [#1](https://github.com/Privinux/privinux/issues/1) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883056) · `Done`) and automated CI gate in [#19](https://github.com/Privinux/privinux/issues/19) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885903) · `To Do`).

---

## 2. Open Application Security Gaps (Must Fix Before Production)

| Severity | Finding | Location | Tracked Issue |
| --- | --- | --- | --- |
| **Critical (P0)** | Hard-coded JWT secret `"your-secret-key"` allows anyone to forge valid admin/user tokens | `pkg/auth/auth.go:13` | [#8](https://github.com/Privinux/privinux/issues/8) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884187) · `To Do`) |
| **Critical (P0)** | `RequireAdmin()` is a no-op; `/api/roles`, `/api/assign-role`, `/api/admin/*` allow any authenticated user | `pkg/middleware/middleware.go`, `pkg/handlers/routes.go` | [#9](https://github.com/Privinux/privinux/issues/9) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884257) · `To Do`) |
| **High (P1)** | `POST /api/logout` only clears cookie; copied tokens remain valid for `TokenLifetime = 1h` | `pkg/handlers/profile.go`, `pkg/auth/auth.go` | [#10](https://github.com/Privinux/privinux/issues/10) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884464) · `To Do`) |
| **High (P1)** | MFA secret not persisted, `POST /api/verify-mfa` is unauthenticated, MFA not enforced at login | `pkg/handlers/mfa.go`, `pkg/models/models.go` | [#15](https://github.com/Privinux/privinux/issues/15) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885203) · `To Do`) |
| **High (P1)** | Old commits still hold `cookies.txt` (JWT signed with default secret) and 39 MB binary; no login/MFA rate limiting | Git history, `pkg/handlers/handlers.go` | [#11](https://github.com/Privinux/privinux/issues/11) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884645) · `To Do`) |
| **High (P1)** | Ephemeral in-memory SSH CA, no `GET /api/ssh-ca`, hardcoded serial `1`, no extensions or issuance audit | `pkg/handlers/ssh.go`, `pkg/sshca/sshca.go` | [#12](https://github.com/Privinux/privinux/issues/12) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884739) · `To Do`), [#13](https://github.com/Privinux/privinux/issues/13) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884887) · `To Do`) |
| **High (P2)** | PAM module uses plaintext HTTP to old `/login`, `snprintf` JSON injection risk, ignores HTTP status | `pam/privinux_pam.c` | [#24](https://github.com/Privinux/privinux/issues/24) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886631) · `Backlog`) |
| **Medium (P2)** | Plaintext DB password in `k8s/deployment.yaml` & mismatched DSN in `cmd/admin.go`; `Policy.Rules` unenforced | `k8s/deployment.yaml`, `cmd/admin.go` | [#22](https://github.com/Privinux/privinux/issues/22) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886313) · `Backlog`), [#17](https://github.com/Privinux/privinux/issues/17) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885622) · `To Do`), [#20](https://github.com/Privinux/privinux/issues/20) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885959) · `Backlog`) |
