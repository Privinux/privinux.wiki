# API & Handler Structure

Go serves **JSON only** under `/api/*` (`pkg/handlers/routes.go`). All legacy HTML routes (`pkg/web/`), templates (`web/templates/`), and form-urlencoded redirect branches were removed in `93fbd3f`.

## Route Map (`pkg/handlers/routes.go`)

| Method & Path | Middleware | Handler | Status / Notes |
| --- | --- | --- | --- |
| `POST /api/register` | Public | `handlers.Register` | Creates user, logs `register`, returns `201 ProfileDTO` |
| `POST /api/login` | Public | `handlers.Login` | Sets `token` cookie + returns `{"token"}`, logs `login` |
| `POST /api/logout` | Public | `handlers.APILogout` | Clears cookie, returns `204`; no server revocation yet |
| `POST /api/verify-mfa` | Public *(gap)* | `handlers.VerifyMFA` | Stateless TOTP check -> see [#15](https://github.com/Privinux/privinux/issues/15) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885203) · `To Do`) |
| `GET /api/profile` | `GinJWTMiddleware` | `handlers.GetProfile` | Returns `ProfileDTO` with `roles` |
| `PUT /api/profile` | `GinJWTMiddleware` | `handlers.APIUpdateProfile` | Updates email/names (409 on duplicate email) |
| `POST /api/roles` | `GinJWTMiddleware` *(gap)* | `handlers.CreateRole` | Should move under `RequireAdmin` -> [#9](https://github.com/Privinux/privinux/issues/9) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884257) · `To Do`) |
| `POST /api/assign-role` | `GinJWTMiddleware` *(gap)* | `handlers.AssignRole` | Should move under `RequireAdmin` -> [#9](https://github.com/Privinux/privinux/issues/9) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884257) · `To Do`) |
| `POST /api/ssh-cert` | `GinJWTMiddleware` | `handlers.RequestSSHCert` | Signs SSH user cert -> [SSH CA Guide](https://github.com/Privinux/privinux/wiki/SSH-CA-Guide-and-Gaps) |
| `POST /api/enable-mfa` | `GinJWTMiddleware` | `handlers.EnableMFA` | Generates stateless TOTP secret + `otpauth://` URL |
| `GET /api/admin/users` | `GinJWTMiddleware` + `RequireAdmin` | `handlers.APIListUsers` | Cursor-paginated `AdminUserDTO` list |
| `GET /api/admin/audit` | `GinJWTMiddleware` + `RequireAdmin` | `handlers.APIListAuditLogs` | Cursor-paginated `AuditLogDTO` with `action`/`user` filters |

> **Tech debt note:** `RequestSSHCert` and `EnableMFA` still perform manual Bearer/cookie JWT parsing internally even though `GinJWTMiddleware` already runs ahead of them.

## Pagination & Error Conventions

### Opaque Cursor Paging (`pkg/handlers/api_admin.go`)
- Query params: `?limit=20` (default `20`, max `100`; non-positive or non-integer returns `400`) and `?cursor=<base64url>`.
- Cursor encodes `<created_at RFC3339Nano UTC>|<uuid>`, sorting `created_at DESC, id DESC` so pagination is stable without offset drift.
- Response envelope: `{ "items": [...], "next_cursor": string | null }`.
- Audit log filters: `?action=<exact>` and `?user=<case-insensitive substring>` (escaping `\`, `%`, `_`).

### Error Format & Frontend Client (`frontend/src/lib/api.ts`)
- Newer Gin handlers return `{"error": "message"}` via `apiError()`. Older `http.ServeMux`-style handlers (`Login`, `Register`, `CreateRole`, `AssignRole`, `RequestSSHCert`, `EnableMFA`, `VerifyMFA`) still emit plain text via `http.Error`.
- `frontend/src/lib/api.ts` handles both JSON `{"error": ...}` and plain text bodies cleanly, and maps `401` (`ApiError.unauthenticated`) and `404/405/501` (`ApiError.notAvailable`).

## Missing API Endpoints (Open Work)
- `GET /api/roles` (populate `/admin/roles` table) -> [#16](https://github.com/Privinux/privinux/issues/16) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885446) · `To Do`)
- `GET/PATCH/DELETE /api/admin/users/:id` & role unassignment -> [#16](https://github.com/Privinux/privinux/issues/16) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885446) · `To Do`)
- `GET /api/activity` (user's own `audit_logs`) -> [#16](https://github.com/Privinux/privinux/issues/16) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885446) · `To Do`)
- `POST /api/profile/password` -> [#16](https://github.com/Privinux/privinux/issues/16) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885446) · `To Do`)
- `GET /api/ssh-ca` (CA public key for `sshd`) -> [#12](https://github.com/Privinux/privinux/issues/12) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884739) · `To Do`)
- `RequireAdmin` enforcement & `Policy.Rules` evaluation -> [#9](https://github.com/Privinux/privinux/issues/9) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884257) · `To Do`), [#20](https://github.com/Privinux/privinux/issues/20) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885959) · `Backlog`)
- OpenAPI 3.1 spec -> [#23](https://github.com/Privinux/privinux/issues/23) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886539) · `Backlog`)
