# Authentication, Sessions & MFA Flow

## Authentication & Session Lifecycle

### Endpoints & Token Delivery
1. **Registration (`POST /api/register`):** Accepts JSON `{username, email, password, first_name, last_name}`, hashes password with `bcrypt.DefaultCost` (`pkg/auth/auth.go`), creates `models.User`, logs `register` via `audit.LogAction`, and returns `201 Created` with `ProfileDTO` (password hash never serialized).
2. **Login (`POST /api/login`):** Verifies username/password via `auth.CheckPassword`, generates HS256 JWT (`user_id`, `username`), logs `login` with port-stripped IP (`audit.hostOnly`), sets the session cookie via `auth.SetAuthCookie`, AND returns `{"token": "<jwt>"}` in JSON for PAM/CLI clients.
3. **Middleware (`pkg/middleware/middleware.go`):** `GinJWTMiddleware` calls `auth.TokenFromRequest(c.Request)`, checking `Authorization: Bearer <token>` first and falling back to the `token` cookie. `ValidateJWT` explicitly restricts signing algorithms to `HS256`.
4. **Cookie Security (`pkg/auth/auth.go`):**
   - Name: `token`, Path: `/`
   - `HttpOnly: true`, `SameSite: Lax`
   - `Secure: IsSecureRequest(r)` (checks `r.TLS != nil` or `X-Forwarded-Proto: https`)
   - `MaxAge`: derived from `auth.TokenLifetime` (**`1 hour`**, unified with JWT `ExpiresAt` in commit `7637188`)
5. **SPA Session Handling (`frontend/src/lib/session.ts`):**
   - Browser never reads or stores the JWT in `localStorage`.
   - `console.tsx` `clientLoader` calls `requireProfile(request)` (`GET /api/profile`); on `401`, redirects to `/login` (and shows toast *"Your session expired. Sign in again."* if `hadSession` was true in that tab).
6. **Logout (`POST /api/logout`):** Intentionally unauthenticated (`APILogout`), clears the `token` cookie with `MaxAge: -1` and returns `204 No Content`.

### Current Auth & Session Gaps
- **Hard-coded JWT secret:** `pkg/auth/auth.go:13` still uses `[]byte("your-secret-key")` -> [#8](https://github.com/Privinux/privinux/issues/8) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884187) · `To Do`).
- **No server-side token revocation:** Clearing the cookie on `/api/logout` does not invalidate copied Bearer/cookie tokens before the 1-hour expiry -> [#10](https://github.com/Privinux/privinux/issues/10) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884464) · `To Do`).
- **No refresh / pre-expiry prompt:** After 1 hour, the SPA redirects back to `/login`; PAM/CLI clients caching tokens past 1 hour receive `401` -> [#10](https://github.com/Privinux/privinux/issues/10) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884464) · `To Do`).
- **No rate limiting & duplicate-register 500:** Login/register lack brute-force throttling ([#11](https://github.com/Privinux/privinux/issues/11) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884645) · `To Do`)); duplicate username/email on register returns `500` instead of `409` ([#20](https://github.com/Privinux/privinux/issues/20) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885959) · `Backlog`)).

---

## MFA (TOTP) Flow

### How Enrollment Works Today
1. **Step 1 — Generate (`/mfa` -> `POST /api/enable-mfa`):** Requires valid JWT; `pkg/handlers/mfa.go` loads the user and generates a TOTP key via `pquerna/otp/totp` (`Issuer: "Privinux"`, `AccountName: user.Email`), returning `{"secret": "...", "url": "otpauth://..."}`.
2. **Step 2 — Add to Authenticator:** Browser dynamically imports `qrcode` (`frontend/src/screens/mfa/route.tsx`) to render a 160px QR image from `url` on a white 192px tile alongside the monospace secret in a `CodeBlock`.
3. **Step 3 — Verify (`POST /api/verify-mfa`):** Submits `{"code": "123456", "secret": "..."}`; validates with `totp.Validate(code, secret)` and returns `{"valid": "true"}` or `401 Invalid code`.

### Current MFA Gaps
- **Stateless only:** `EnableMFA` does **not** save the TOTP secret on `models.User`.
- **Unauthenticated verify endpoint:** `POST /api/verify-mfa` sits in the public route group (`pkg/handlers/routes.go:16`) and validates against the caller-supplied `secret`.
- **Not enforced at login:** `Login` never checks or prompts for MFA.
- **No recovery codes or status flag:** `ProfileDTO` does not return `mfa_enabled`, so `/overview` accurately displays `Not available yet` and `/mfa` step 3 notes *"Privinux does not ask for this code at sign-in yet."*

All MFA completion work is tracked in [#15](https://github.com/Privinux/privinux/issues/15) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885203) · `To Do`).
