# Security policy

English · [Français](SECURITY.fr.md) · [Deutsch](SECURITY.de.md)

Ongola Express holds personal data (national identity card numbers and scans, phone numbers, addresses, live positions of couriers) and handles cash. Security issues are treated as the highest priority.

## Supported versions

| Version | Supported |
|---|---|
| `main` and the latest release | Yes |
| Older releases | No: upgrade to the latest release |

## Reporting a vulnerability

**Do not open an issue or a pull request for a vulnerability**, and do not discuss it in a shared channel.

1. Open a private report: **Security** tab of this repository → **Report a vulnerability**.
2. Describe the issue, the affected component and version or commit, the steps to reproduce, and the impact you expect.
3. Do not access, change or keep data that is not yours, and do not test against the production server without written permission.

You will get an acknowledgement within **3 working days** and an assessment within **10 working days**. A fix for a confirmed issue is released as soon as it is ready, and the reporter is told before the details are shared further.

## Security design in brief

- **Passwords:** argon2id, constant-time comparison, login throttling per account and per client address.
- **Sessions:** 15-minute JWT access tokens; single-use rotating refresh tokens, stored hashed; reuse of an old one revokes every session of the user. Dashboard refresh tokens live in an `HttpOnly`, `Secure`, `SameSite=Strict` cookie; a custom header blocks cross-site requests.
- **Authorization:** one permission per route, plus ownership checks in the services.
- **Personal data:** AES-256-GCM, bound to its row; HMAC-SHA256 blind indexes for lookups; viewing a document scan is audited.
- **Tracking links:** 256-bit tokens, stored hashed, expiring 24 h after the order closes; no-store, no-referrer, no-index.
- **Browser:** strict Content Security Policy without inline code, `nosniff`, `Referrer-Policy`, `Permissions-Policy`; WebSocket origin checked.
- **Uploads:** size limit, content type sniffed, server-generated keys.
- **Accountability:** append-only audit log enforced by a database trigger.
- **Containers:** distroless, non-root, no shell.

More context in the [architecture](docs/architecture.md#5-security-architecture).
