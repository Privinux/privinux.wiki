# Architecture & Repository Layout

## Current vs Target Runtime Topology

### Current Dev Topology (Merged `main`)
- **Backend (`privinux serve` on `:8080`):** Go 1.26 / Gin / GORM / PostgreSQL. Serves `/api/*` JSON endpoints only (legacy HTML routes in `pkg/web` were removed in `93fbd3f`).
- **Frontend (`frontend/` on `:5173`):** React 19 + React Router v8 (SPA mode + prerendered `/`), built with Vite 8. Dev server proxies `/api/*` to `PRIVINUX_API` (default `http://localhost:8080`), keeping browser requests on a single origin so the `httpOnly` session cookie works without CORS.
- **Database:** PostgreSQL 5432 (`DATABASE_URL` env var; local fallback `host=localhost user=privinux password=privinux dbname=privinux port=5432 sslmode=disable`).

### Target Two-Container Topology (`DESIGN.md`)
- **`frontend` container:** Serves static React assets and prerendered `/` HTML, reverse-proxying `/api/*` to `backend` (no Node runtime in production). Tracked in [#18](https://github.com/Privinux/privinux/issues/18) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885803) · `To Do`).
- **`backend` container:** Minimal Go runtime serving `/api/*` only.
- **PostgreSQL + Host Modules:** Managed PostgreSQL; C PAM (`pam/`) and NSS (`nss/`) modules run directly on target Linux hosts.

## Repository Map

| Path | Responsibility | Status / Tracking |
| --- | --- | --- |
| `cmd/main.go` | Cobra `serve` CLI, DB init, mounts `/api` | Active; unified env config tracked in [#17](https://github.com/Privinux/privinux/issues/17) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885622) · `To Do`) |
| `cmd/admin.go` | `admin create-user` CLI command | **Stub** (prints only, wrong DSN password) -> [#17](https://github.com/Privinux/privinux/issues/17) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885622) · `To Do`) |
| `pkg/db/db.go` | PostgreSQL GORM init + `AutoMigrate` | Active; versioned migrations in [#23](https://github.com/Privinux/privinux/issues/23) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886539) · `Backlog`) |
| `pkg/db/oracle*.go` | Experimental Oracle dialector behind `//go:build oracle` | Non-functional WIP -> [#6](https://github.com/Privinux/privinux/issues/6) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883905) · `In Progress`) |
| `pkg/models/` | `User`, `Role`, `Policy`, `AuditLog` (UUID `BeforeCreate` hooks) | Active; `Policy.Rules` unused -> [#20](https://github.com/Privinux/privinux/issues/20) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885959) · `Backlog`) |
| `pkg/auth/` | bcrypt, HS256 JWT (`TokenLifetime = 1h`), cookie helpers | Active; hard-coded secret -> [#8](https://github.com/Privinux/privinux/issues/8) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884187) · `To Do`) |
| `pkg/middleware/` | `GinJWTMiddleware`, `RequireAdmin` stub | `RequireAdmin` no-op -> [#9](https://github.com/Privinux/privinux/issues/9) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884257) · `To Do`) |
| `pkg/handlers/` | JSON-only `/api/*` route handlers & DTOs | Active -> [API & Handler Structure](https://github.com/Privinux/privinux/wiki/API-and-Handler-Structure) |
| `pkg/sshca/` | Ephemeral RSA-2048 CA + 24h SSH cert signing | Partial -> [SSH CA Guide & Gaps](https://github.com/Privinux/privinux/wiki/SSH-CA-Guide-and-Gaps) |
| `pkg/audit/` | `LogAction` (strips port from IP via `hostOnly`) | Active; expand events -> [#20](https://github.com/Privinux/privinux/issues/20) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885959) · `Backlog`) |
| `frontend/` | React 19 + Vite + Base UI + Tailwind v4 SPA | Active -> [Frontend Design System](https://github.com/Privinux/privinux/wiki/Frontend-Design-System-and-Console) |
| `pam/`, `nss/` | Linux PAM/NSS C modules | Prototype / stub -> [#24](https://github.com/Privinux/privinux/issues/24) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886631) · `Backlog`), [#25](https://github.com/Privinux/privinux/issues/25) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886691) · `Backlog`) |
| `k8s/deployment.yaml`, `Dockerfile` | Legacy single-container deployment artifacts | Needs split & hardening -> [#18](https://github.com/Privinux/privinux/issues/18) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885803) · `To Do`), [#22](https://github.com/Privinux/privinux/issues/22) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886313) · `Backlog`) |
| `PRODUCT.md`, `DESIGN.md`, `UI_TEMPLATES.md`, `docs/PROJECT_STATUS.md` | Product, visual design, templates, and pre-redesign audit | Docs sync underway -> [#7](https://github.com/Privinux/privinux/issues/7) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883986) · `In Progress`) |

## Related Issues & Project Cards
- Done: [#3](https://github.com/Privinux/privinux/issues/3) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883392) · `Done`)
- In Progress: [#6](https://github.com/Privinux/privinux/issues/6) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883905) · `In Progress`), [#7](https://github.com/Privinux/privinux/issues/7) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883986) · `In Progress`)
- To Do / Backlog: [#17](https://github.com/Privinux/privinux/issues/17) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885622) · `To Do`), [#18](https://github.com/Privinux/privinux/issues/18) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885803) · `To Do`), [#23](https://github.com/Privinux/privinux/issues/23) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886539) · `Backlog`), [#26](https://github.com/Privinux/privinux/issues/26) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886872) · `Backlog`)
