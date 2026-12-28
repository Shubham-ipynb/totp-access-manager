# Shared TOTP / MFA Access Manager

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![TOTP](https://img.shields.io/badge/RFC%206238-TOTP-0F766E)
![Encryption](https://img.shields.io/badge/secrets-Fernet%20encrypted-5B21B6)
![Tests](https://img.shields.io/badge/assertions-81%20%2B%2099-16A34A)

A internal service that solves an ugly, common problem: **a team shares accounts that are protected
by two-factor authentication, and the second factor lives on one person's phone.**

It stores TOTP seeds encrypted, generates codes on demand, and shows each code only to the roles
entitled to it — with every reveal written to an audit log.

> **About the screenshots.** This repository is a design write-up, not the source. Every screen below
> is the real interface rendered against **invented demo data**: fictional platforms, fictional
> addresses, invented six-digit codes. **No real TOTP seed, no real account, no employer or client
> data appears anywhere here**, and no application source is published.

---

## The problem

Shared operational accounts — cloud consoles, billing portals, marketplace seller accounts, mail
relays — are protected by TOTP. In practice the seed gets enrolled on a single person's phone. That
produces three failures, all of which happen:

1. **The bottleneck.** That person is asleep, on leave, or in a meeting, and nobody can log in.
2. **The leak.** The workaround is screenshotting the QR code into a group chat, which is now a
   permanent plaintext copy of the seed in a place nobody controls.
3. **The blind spot.** There is no record of who used which shared account, or when.

## What it does

- **Stores TOTP seeds encrypted** with Fernet, never in plaintext at rest, never displayed after
  enrolment.
- **Generates codes server-side** on a 30-second window, so the seed never reaches the browser.
- **Scopes every secret to roles.** Six roles; a secret marked *admin only* is invisible to everyone
  else — not greyed out, not present in the response at all.
- **Gates account creation behind Google OAuth plus explicit admin approval.** Signing in with a
  company Google account gets you a *pending* record, not access.
- **Groups secrets by platform** so the operator view stays readable as the list grows.
- **Logs every reveal, enrolment, role grant and failed attempt** with actor, target and timestamp.

---

## Architecture

```mermaid
flowchart TB
    U["User"] --> O["Google OAuth<br/>company domain"]
    O --> P{"Account known?"}
    P -->|no| PEND["Pending queue<br/>awaits admin approval"]
    P -->|yes| S["Session<br/>role attached"]
    S --> RBAC{"Role check<br/>per secret"}
    RBAC -->|permitted| GEN["TOTP generator<br/>RFC 6238, 30s window"]
    RBAC -->|denied| X["Omitted from response"]
    VAULT[("Encrypted seed store<br/>Fernet")] --> GEN
    GEN --> CODE["6-digit code<br/>+ seconds remaining"]
    GEN --> AUD["Audit log"]
    PEND --> ADM["Admin console"]
    ADM --> VAULT
```

**Why codes are generated server-side.** The alternative — shipping the seed to the browser and
computing the code in JavaScript — is simpler and completely defeats the point. The seed is the
secret; the code is disposable. Only the disposable thing crosses the wire.

**Why denied secrets are omitted, not hidden.** A UI that renders a row and disables it has already
sent the data. Authorisation is applied when the response is built, so an unauthorised secret is never
serialised at all.

---

## The interface

### Operator view
Live codes for the secrets this role is entitled to, pinned favourites first, grouped by platform,
with the countdown on the current 30-second window.

![Operator view](docs/user.png)

### Admin console
Enrol a secret, assign it to a platform group, and choose which roles may ever see it. The secret
field accepts Base32 and is never rendered back.

![Admin console](docs/admin.png)

### Audit log
Every enrolment, reveal, role grant and failed sign-in, searchable.

![Audit log](docs/audit.png)

### Sign-in
Google OAuth against the company domain; unknown accounts land in the pending queue.

![Sign in](docs/login.png)

---

## Engineering decisions

| Decision | Why |
|---|---|
| **Server-side code generation** | The seed never leaves the server. A compromised browser session leaks one 30-second code, not permanent access. |
| **Fernet for seeds at rest** | Authenticated encryption — a tampered ciphertext fails loudly rather than decrypting to garbage. |
| **Approval queue rather than domain auto-grant** | "Has a company Google account" is not "should hold the production cloud root factor". A human decides. |
| **Authorisation at serialisation** | Filtering in the template leaves the data in the response. Filtering when the response is built means it was never there. |
| **Per-secret role lists, not a global tier** | Access to the billing portal and access to the cloud root account are not the same permission and should never be one checkbox. |
| **81- and 99-assertion test suites** | Auth and crypto code is exactly where a silent regression is most expensive and least visible. |

## Stack

**Python** · **Flask** · **pyotp (RFC 6238)** · **Fernet / cryptography** · **Google OAuth 2.0** ·
**SQLite** · **role-based access control** · **nginx** · **Linux**

**Scale in production:** 32 users, 6 roles, secrets grouped across cloud, workspace, marketplace and
finance platforms.

## More of the interface

**Account**

**Admin  Access**

**Audit trail**

**Client cases**

**Admin  Groups**

**Admin  Holidays**

**Admin  Import**

**Settings**

**Unmatched payslips**

---

*Design write-up only. No source code, seeds, credentials, employer data or client data are published
here. All screenshots are rendered from invented demo data.*
