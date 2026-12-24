# Threat model: Ritual Cue

Draft from `README.md` and `AGENTS.md`. Jim owns the "accepted" list; correct it. See also `docs/database-runtime-access.md`, `docs/database-backups.md` and `docs/app-store-privacy.md`.

## What is worth protecting

1. Accounts and sessions: short-lived access tokens and rotating refresh tokens.
2. Each user's tasks and completion history (a record of daily routines).
3. `SESSION_SECRET`, the Apple web private key, OAuth client secrets, and both database credentials.
4. The admin page.

## Who can do what

- **A signed-in user:** their own tasks only.
- **Admins** (`ADMIN_EMAILS`): the `/admin` dashboard, which shows health and configuration states, never values.
- **The weekly-review routine:** one read-only weekly summary with its own token.
- **The runtime database role:** reads and writes data; cannot change schema.
- **The migration role:** used only by a separate `db:migrate` process run by the owner.

## Threats we defend against

- Refresh token theft on the web: the token lives in an `HttpOnly` cookie, not in JavaScript, and rotates. On iPhone it is in the Keychain.
- Provider token misuse: Google and Apple tokens are exchanged for the app's own tokens and verified against the right client ids (web and iOS clients are separate).
- Rate-limit evasion with forged headers: `TRUST_PROXY_HOPS` is set to the exact number of trusted proxies and the Node port is not reachable directly.
- The app repairing or altering its own schema: startup only checks the reviewed contract. The runtime never receives migration credentials or membership in the object-owner role.
- Secrets leaking through the admin page.
- **Local dev sign in** in production: offered on localhost only.

## Accepted, by decision

- Without Postgres, local development stores data in a JSON file.
- `TRUST_PROXY=true` is still accepted as a one-hop compatibility setting.
- The repository is public.

## Rules for changes

- Schema changes need an updated contract, an explicit migration, reviewed grants and a compatible rollback floor.
- A new admin view shows whether something is configured, never its value.
- Keep the authentication contract in step with CubbyLog, which it mirrors.
