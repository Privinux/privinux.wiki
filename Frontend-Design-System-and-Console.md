# Frontend Design System & Console

Synthesizes `PRODUCT.md`, `DESIGN.md`, `UI_TEMPLATES.md`, and the shipped implementation in `frontend/`.

## Stack & Architectural Choices
- **Framework:** React 19 + TypeScript + Vite 8 + React Router v8 framework mode (`ssr: false`, `prerender: ["/"]` in `frontend/react-router.config.ts`).
- **Primitives & Icons:** Base UI (`@base-ui/react`: AlertDialog, Dialog, Toast, Tooltip) + Lucide (`lucide-react`, 16px, 1.5px stroke) + `qrcode` for client-side TOTP QR rendering.
- **No external network requests:** Self-hosted `@fontsource` fonts (`Source Serif 4` for landing display headline only, `IBM Plex Sans` UI, `IBM Plex Mono` keys/certs/IPs/secrets/timestamps) for air-gapped environments.
- **Vite dev pre-bundling:** `frontend/vite.config.ts` explicitly sets `optimizeDeps.include` for `@base-ui/react/*`, `lucide-react`, and `qrcode` so Vite never reloads the page mid-flow on first route visit (fix `ce07e3c`).

## Visual Tokens & Rules (`frontend/src/styles/tokens.css`)
- **Paper Neutrals & Single Accent:** Page `#FAFAF8`, Surface `#FFFFFF`, Subtle `#F3F2EF`, Borders `#E4E2DD`/`#CFCBC3`, Ink `#1B1A17`/`#5E5A52`/`#8A857B`, Navy Accent `#1F3A5F`.
- **Semantic Status Only:** `success` (`#2E6B45`), `warning` (`#8A5B12`), `danger` (`#A33A2B`). Status always includes a text label (`Available`, `In progress`, `Planned`, `Not available yet`).
- **4px Grid & Measures:** Forms max `35rem` (560px), Auth card `25rem` (400px), Landing `70rem`, Console `75rem`. Touch targets `>= 44px` via `@custom-variant coarse`.
- **Honesty Principle:** Unimplemented features show `Not available yet` instead of faking enrollment or certificate state.

## Shared Components (16 in `frontend/src/components/`)
`app-shell`, `badge`, `button`, `code-block`, `data-table` (desktop/tablet table + stacked mobile cards), `dialog` (including `ConfirmDialog`), `empty-state`, `field`, `navigation` (desktop 240px sidebar, tablet 64px rail, mobile drawer titled *"Navigation"*), `page-header`, `panel`, `skeleton`, `status-pill`, `stepper`, `toast`, `top-bar`.

## Route Map (`frontend/src/routes.ts`)

| Path | Area | Notes |
| --- | --- | --- |
| `/` | Public (prerendered) | Positioning headline, example SSH cert terminal block, honest AD comparison table |
| `/login`, `/register`, `/logout` | Public | Cookie session auth; `redirectIfSignedIn` sends logged-in users to `/overview` |
| `/overview`, `/ssh`, `/mfa`, `/profile`, `/activity` | My access | Behind `requireProfile`; `/overview` & `/activity` honest on unbacked rows |
| `/admin/users`, `/admin/roles`, `/admin/audit` | Administration | Cursor-paged tables, row Details dialog on Audit; role list `Not available yet` |
| `/dashboard`, `/ssh-cert`, `/enable-mfa`, `/profile/edit`, `/audit`, `/roles` | Legacy redirects | Preserves old template URLs cleanly |

## Completed & Remaining Frontend Work
- Done: [#2](https://github.com/Privinux/privinux/issues/2) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883167) · `Done`), [#5](https://github.com/Privinux/privinux/issues/5) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327883769) · `Done`)
- Open: [#9](https://github.com/Privinux/privinux/issues/9) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884257) · `To Do`) (hide admin nav for non-admins), [#16](https://github.com/Privinux/privinux/issues/16) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885446) · `To Do`) (wire roles/users/activity/password), [#21](https://github.com/Privinux/privinux/issues/21) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327886238) · `Backlog`) (dark theme toggle, tablet & TOTP tests), [#18](https://github.com/Privinux/privinux/issues/18) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885803) · `To Do`) (static runtime container)
