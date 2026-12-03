# Feature parity inventory

Compared in December 2026 against public product docs: [JumpCloud](https://jumpcloud.com/platform), [Okta Workforce Identity](https://www.okta.com/products/workforce-identity/), [CyberArk PAM](https://docs.cyberark.com/pam-self-hosted/latest/en/content/pasimp/introducing-the-privileged-account-security-solution-intro.htm), and the [Teleport feature matrix](https://goteleport.com/docs/feature-matrix). Teleport Community is called out where a capability is Enterprise-only.

The index issue is [#27](https://github.com/Privinux/privinux/issues/27). Every new gap is a sub-issue of that index and a card on the [roadmap board](https://github.com/orgs/Privinux/projects/1/views/1), all in **Backlog**.

## Inventory

| Capability | JumpCloud | Okta | CyberArk | Teleport | Privinux | Tracking |
| --- | --- | --- | --- | --- | --- | --- |
| User directory | Yes | Yes | Privileged accounts | Yes | Register and profile | [#16](https://github.com/Privinux/privinux/issues/16), [#17](https://github.com/Privinux/privinux/issues/17) |
| Groups, assigned to roles and policies | Yes | Yes, group rules | Roles and safes | Via the IdP | None | [#28](https://github.com/Privinux/privinux/issues/28) |
| Roles and RBAC | Yes | Yes | Yes | Yes, community | Model only, admin check is a no-op | [#9](https://github.com/Privinux/privinux/issues/9), [#20](https://github.com/Privinux/privinux/issues/20) |
| SSO as an IdP (SAML, OIDC) | Yes | Yes | Privileged SSO via PSM | Yes | None | [#30](https://github.com/Privinux/privinux/issues/30) |
| Sign-in via an upstream IdP | AD, Google, and others | HR, AD, IdPs | Enterprise directories | OIDC, SAML; community is GitHub | Local password only | [#31](https://github.com/Privinux/privinux/issues/31) |
| SCIM and joiner, mover, leaver | Yes | Yes | Identity lifecycle | Enterprise | None | [#32](https://github.com/Privinux/privinux/issues/32) |
| LDAP and RADIUS served by the product | Cloud LDAP, Cloud RADIUS | LDAP interface, RADIUS | No | No | Planned as a client of OpenLDAP only | [#33](https://github.com/Privinux/privinux/issues/33), [#26](https://github.com/Privinux/privinux/issues/26) |
| TOTP MFA, stored and enforced | Yes | Yes | Yes | Per-session MFA | Enrollment UI only | [#15](https://github.com/Privinux/privinux/issues/15) |
| WebAuthn, passkeys, push | Yes | FastPass, push | Yes | Hardware keys are Enterprise | None | [#34](https://github.com/Privinux/privinux/issues/34) |
| Self-service password reset | Yes | Yes | Vault checkout | Local users | Signed-in change is [#16](https://github.com/Privinux/privinux/issues/16) | [#35](https://github.com/Privinux/privinux/issues/35) |
| Access reviews | Limited | Identity Governance | Yes | Enterprise access lists | None | [#36](https://github.com/Privinux/privinux/issues/36) |
| Service accounts and scoped API tokens | Yes | Yes | API users | Bots | User sessions only | [#37](https://github.com/Privinux/privinux/issues/37) |
| Just-in-time access | Through groups and policies | Workflows | EPM elevation | Access requests; community is CLI-only | Standing grants | [#38](https://github.com/Privinux/privinux/issues/38) |
| Session recording, live view, terminate | No | No | PSM, text and video | Yes, including community | None | [#39](https://github.com/Privinux/privinux/issues/39) |
| Privileged credential vault and rotation | SSH keys, passwords | No | Core product | No | None | [#40](https://github.com/Privinux/privinux/issues/40) |
| Dynamic secrets for workloads | No | No | Secrets Manager | Machine identity add-on | None | [#41](https://github.com/Privinux/privinux/issues/41) |
| Endpoint privilege elevation | Device policies | No | EPM | No | None | [#42](https://github.com/Privinux/privinux/issues/42) |
| Device trust and conditional access | MDM, device trust, CAPs | Device Access, posture | Endpoint context | Device trust is Enterprise | User only | [#43](https://github.com/Privinux/privinux/issues/43) |
| Kubernetes, database, and desktop access | Servers | Apps via SSO | PSM for Windows and SSH | SSH, Kubernetes, DB, RDP | SSH certificate only | [#44](https://github.com/Privinux/privinux/issues/44), [#12](https://github.com/Privinux/privinux/issues/12) |
| Machine and workload identity | Devices | No | Workload secrets | Machine & Workload Identity | None | [#45](https://github.com/Privinux/privinux/issues/45) |
| SSH certificates | SSH key management | No | PSM for SSH | Core, community | Issued, CA is ephemeral | [#12](https://github.com/Privinux/privinux/issues/12), [#13](https://github.com/Privinux/privinux/issues/13), [#14](https://github.com/Privinux/privinux/issues/14) |
| Host login (PAM, NSS) | Agent | Device Access agents | Endpoint agent | Node agent | C stubs | [#24](https://github.com/Privinux/privinux/issues/24), [#25](https://github.com/Privinux/privinux/issues/25) |
| Audit log | Yes | Yes | Vault audit | Structured logs, community | Register and login only | [#20](https://github.com/Privinux/privinux/issues/20) |
| SIEM export and access reports | Reporting | Reports, log streaming | SIEM integrations | SIEM export, community | Table in the console | [#46](https://github.com/Privinux/privinux/issues/46) |
| Multi-tenant isolation | Separate orgs | Orgs | Separate vaults | Cluster RBAC, not tenants | Single database | [#29](https://github.com/Privinux/privinux/issues/29) |
| Break-glass access | Admin recovery | Emergency access | Break-glass accounts | Local auth fallback | None | [#47](https://github.com/Privinux/privinux/issues/47) |
| Session revocation | Yes | Yes | Yes | Session locks are Enterprise | Cookie clear only | [#10](https://github.com/Privinux/privinux/issues/10) |
| Rate limiting | Yes | Yes | Yes | Proxy controls | None | [#11](https://github.com/Privinux/privinux/issues/11) |

## What this comparison does not copy

A full MDM, a no-code workflow builder, identity threat scoring, and a SaaS control plane are products of their own. [#43](https://github.com/Privinux/privinux/issues/43) is device trust and conditional access, not JumpCloud MDM. [#29](https://github.com/Privinux/privinux/issues/29) is isolation for a later cloud offering, not that offering.

## New issues

[#27](https://github.com/Privinux/privinux/issues/27) through [#47](https://github.com/Privinux/privinux/issues/47). Milestone [M6: Multi-Tenancy & Cloud Readiness](https://github.com/Privinux/privinux/milestone/7) holds tenancy, device trust, dynamic secrets, and workload identity. Groups are [M2](https://github.com/Privinux/privinux/milestone/3) at P1.
