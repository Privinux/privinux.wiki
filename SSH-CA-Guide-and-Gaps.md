# SSH Certificate Authority: Usage, Architecture & Current Gaps

## Why Privinux Uses an SSH CA
Without a Certificate Authority, every Linux host must maintain `~/.ssh/authorized_keys` lists per user. Onboarding or revoking an engineer requires updating keys across every machine. With an SSH CA:
1. Every host trusts **one CA public key** via OpenSSH `TrustedUserCAKeys`.
2. Users keep their normal local SSH keypair (`id_ed25519` / `id_ed25519.pub`).
3. Privinux signs the user's public key into a **short-lived OpenSSH user certificate** (`-cert.pub`) embedding allowed usernames (principals) and an expiration timestamp.
4. Access revocation becomes natural certificate expiration instead of fleet-wide key cleanup.

## Target End-to-End Flow

```
[Admin / Host Provisioning (once per host)]
  GET /api/ssh-ca  --->  /etc/ssh/trusted_user_ca_keys.pub
  sshd_config:
    TrustedUserCAKeys /etc/ssh/trusted_user_ca_keys.pub
    AuthorizedPrincipalsFile /etc/ssh/auth_principals/%u

[Engineer Login Flow]
  1. Engineer authenticates to Privinux (/login + MFA)
  2. Pastes ~/.ssh/id_ed25519.pub on /ssh -> POST /api/ssh-cert
  3. Saves signed cert next to private key (id_ed25519-cert.pub)
  4. Runs: ssh user@linux-host  -->  sshd verifies CA signature, principal & TTL
```

## What Works Today
- **Signing logic (`pkg/sshca/sshca.go`):**
  - `GenerateCACert()` generates a 2048-bit RSA keypair and self-signed X.509 cert.
  - `SignUserCert(caCert, caKey, username, pubKey)` parses the CA private key and signs an `ssh.UserCert` with `KeyId = username`, `ValidPrincipals = [username]`, `ValidAfter = now`, `ValidBefore = now + 24h`, `Serial = 1`.
- **API endpoint (`pkg/handlers/ssh.go`):**
  - `POST /api/ssh-cert` accepts `{"public_key": "..."}`, parses the key with `ssh.ParseAuthorizedKey`, calls `SignUserCert`, and returns `{"certificate": "<OpenSSH cert line>"}`.
- **Frontend UI (`frontend/src/screens/ssh/route.tsx` & `frontend/src/lib/ssh.ts`):**
  - Validates public key prefixes live (and warns if a private key is pasted).
  - Parses the returned OpenSSH binary certificate blob in the browser (`readCertificate()`) to show real principals and local/UTC expiry, plus Copy and `privinux-cert.pub` Download buttons.

## Critical Current Gap: Nothing Trusts the Certificates Yet
> **Key Reality Check:** Only `RequestSSHCert` (`pkg/handlers/ssh.go`) consumes the SSH CA today. Nothing on any Linux host or inside PAM/NSS trusts the issued certificates yet, and restarts break continuity.

Specifically, **8 gaps** prevent real host logins today:
1. **Ephemeral in-memory CA key:** `pkg/handlers/ssh.go` runs `init()` to call `sshca.GenerateCACert()` on every startup and stores `caCert`/`caKey` in package variables. Restarting the API destroys the CA, invalidating every previously issued certificate, and multiple replicas would each create a different CA. Tracked in [#12](https://github.com/Privinux/privinux/issues/12) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884739) · `To Do`).
2. **No CA public key endpoint:** Nothing exposes the OpenSSH CA public key (`GET /api/ssh-ca`) for `sshd` `TrustedUserCAKeys`. Tracked in [#12](https://github.com/Privinux/privinux/issues/12) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884739) · `To Do`).
3. **Unused X.509 wrapper & unsafe PEM parsing:** `GenerateCACert` creates an unused X.509 certificate; `SignUserCert` ignores the `x509.ParseCertificate` error and dereferences `caBlock.Bytes` / `keyBlock.Bytes` without nil checks. Tracked in [#12](https://github.com/Privinux/privinux/issues/12) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884739) · `To Do`).
4. **Hardcoded `Serial: 1`:** Every certificate shares serial `1`, breaking audit correlation and Key Revocation Lists (KRL). Tracked in [#13](https://github.com/Privinux/privinux/issues/13) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884887) · `To Do`).
5. **Missing OpenSSH extensions:** `Permissions.Extensions` is empty (no `permit-pty`, `permit-user-rc`, `permit-port-forwarding`), which causes interactive shells to fail under standard `sshd` configurations. Tracked in [#13](https://github.com/Privinux/privinux/issues/13) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884887) · `To Do`).
6. **No role-to-principal mapping or configurable TTL:** `ValidPrincipals` is fixed to `[username]` and TTL is hardcoded to 24 hours. Tracked in [#13](https://github.com/Privinux/privinux/issues/13) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884887) · `To Do`).
7. **No audit logging or persistence:** `RequestSSHCert` does not call `audit.LogAction`, and issued certificates are not recorded in Postgres (so `/overview` shows `Not available yet`). Tracked in [#13](https://github.com/Privinux/privinux/issues/13) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884887) · `To Do`).
8. **No host verification or `sshd` guide:** No end-to-end test against `sshd` or PAM/NSS integration exists yet. Tracked in [#14](https://github.com/Privinux/privinux/issues/14) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885061) · `To Do`).

## SSH CA Tracking
- [#12](https://github.com/Privinux/privinux/issues/12) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884739) · `To Do`)
- [#13](https://github.com/Privinux/privinux/issues/13) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327884887) · `To Do`)
- [#14](https://github.com/Privinux/privinux/issues/14) ([card](https://github.com/orgs/Privinux/projects/1/views/1?pane=issue&itemId=327885061) · `To Do`)
