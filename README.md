
# OXDT — OpeX Developer Tool

OXDT (OpeX Developer Tool) is a developer portal for **Just Developers**.

This repository contains the **M-ACCESS** frontend: a lightweight browser-based space for approved members to read developer announcements and updates.

## M-ACCESS

M-ACCESS is intended for regular members of Just Developers.

Its initial scope is deliberately small:

- View global announcements.
- Read developer notices and updates.
- Access member-facing information made available by the OXDT backend.

M-ACCESS is not intended to contain high-privilege administrative commands or the most powerful OpeX controls.

## Access and authentication

The frontend may be publicly reachable, but access to member information and protected actions must be controlled by the backend.

The planned sign-in flow is:

1. A member signs in with Google.
2. The frontend sends the Google identity token to the OXDT backend.
3. The backend verifies the token and checks that the account is verified.
4. The backend checks the verified account against its private member allowlist.
5. The backend grants an authenticated session only when the account is authorized.

The backend must make authorization decisions. It must not trust an email address or permission value supplied only by browser JavaScript.

## Architecture

The project is intended to keep the public interface separate from private services:

- **OXDT M-ACCESS frontend:** browser interface hosted as a static website.
- **OXDT backend:** authentication, member verification, sessions, and announcement delivery.
- **Private member data:** the authorized member list stays on the backend and is never bundled into the frontend.

Any future connection to OpeX services must use authenticated server-to-server requests and narrowly scoped permissions.

## Security notes

- Never place API secrets, private keys, or the member allowlist in this repository's frontend files.
- Treat all browser requests as untrusted until the backend verifies the session and permissions.
- Keep privileged operations outside M-ACCESS.
- Do not expose private backend credentials to the browser.

## Project status

OXDT M-ACCESS is under development. The features and flows described above are the intended design; they should not be considered implemented until the corresponding code and backend services are in place.

---

**Just Developers**  
OXDT — OpeX Developer Tool
