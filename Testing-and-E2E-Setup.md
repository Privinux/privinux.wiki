# Testing & End-to-End Verification Setup

## 1. Automated Unit & Package Tests

### Go Tests (Pure Go, No CGO Required)
```powershell
go build ./...
go build -tags oracle ./...
go vet ./...
go test ./...
```
- Uses `github.com/glebarez/sqlite` (pure-Go SQLite) in `pkg/handlers/handlers_test.go` so `go test ./...` runs without GCC/CGO.
- **`pkg/audit/audit_test.go`:** verifies `hostOnly()` strips IPv4/IPv6 ports (`[::1]:50549` -> `::1`).
- **`pkg/auth/auth_test.go`:** verifies `GenerateJWT` expiry matches `TokenLifetime` (`1h`).
- **`pkg/handlers/handlers_test.go`:** 8 tests covering registration (DTO hides password hash), login (cookie + token), cookie vs Bearer auth, logout cookie clear, profile get/update (409 on duplicate email), cursor pagination & filters on `/api/admin/users` and `/api/admin/audit`.

### Frontend Checks
```powershell
cd frontend
npm ci
npm run typecheck   # react-router typegen && tsc
npm run build       # Vite build + prerender / + SPA fallback
```

### Security Scans
```powershell
govulncheck -show verbose ./...
cd frontend && npm audit
```

---

## 2. Local Dev & End-to-End Stack

### Prerequisites
- PostgreSQL running on `localhost:5432` (database `privinux`, user `privinux`, password `privinux` — e.g. via Docker).
- Go `1.26+` (verified on `1.27.4`) and Node `24+`.
- Note: There is **no default seeded admin user** in the codebase today. In the current local dev database, `tester` exists as a regular non-role user (and legacy `alice` was deleted).

### Running Both Processes
```powershell
# Terminal 1: Go API on :8080
go run ./cmd serve

# Terminal 2: React Vite dev server on :5173 (proxies /api -> :8080)
cd frontend
npm run dev -- --host localhost
```

---

## 3. E2E Suites & Coverage

Currently maintained as standalone verification harnesses (to be promoted into the repository under [#21](https://github.com/Privinux/privinux/issues/21) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886238) · `Backlog`)):

1. **API E2E (`e2e.ps1` — 13/13 passing):**
   - Registers fresh user, checks bad login (`401`), good login cookie jar (`200`), `GET /api/profile`, `PUT /api/profile`, empty email validation (`400`), `/api/admin/users?limit=2`, `/api/admin/audit?limit=3&action=login`, invalid limit (`400`), `POST /api/logout` (`204`), and unauthenticated `/api/profile` (`401`).
   - Also verifies legacy HTML routes (`/`, `/login` on `:8080`) return `404` and `application/x-www-form-urlencoded` posts to `/api/login` return `400`.
2. **Browser E2E (Playwright + headless Edge, `browser-e2e.mjs` — 28/28 passing):**
   - Invalid & valid login -> `/overview` honesty check (`Not available yet` rows, `No roles assigned`)
   - Profile edit toast & read-only username
   - SSH certificate flow: private-key detection warning, valid Ed25519 key recognition, real `ssh-ed25519-cert-v01@openssh.com` issuance & principal/validity parsing
   - MFA stepper: TOTP secret + QR `<img>` rendering + inline error on invalid 6-digit code
   - Activity placeholder, Admin Users table, Role create toast, Admin Audit rows + Details modal
   - Sign out -> protected route redirect -> legacy `/dashboard` redirect
   - Mobile viewport (`390x844`, zero horizontal overflow, `Navigation` drawer)
   - Landing page hero headline & capability status table

### Known Testing Gaps
- Valid TOTP verification success path (requires generating live TOTP code in test) -> [#21](https://github.com/Privinux/privinux/issues/21) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886238) · `Backlog`)
- Tablet collapsed rail layout (`640–1023px`) & dark theme contrast -> [#21](https://github.com/Privinux/privinux/issues/21) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886238) · `Backlog`)
- Real `sshd` SSH certificate handshake -> [#14](https://github.com/Privinux/privinux/issues/14) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885061) · `To Do`)
- GitHub Actions CI still points to Go `1.21` and lacks frontend & vulnerability checks -> [#19](https://github.com/Privinux/privinux/issues/19) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885903) · `To Do`)
