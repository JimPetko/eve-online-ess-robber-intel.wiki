## Report a vulnerability

Report security problems privately through GitHub's private vulnerability reporting:

1. Open the repository's [Security tab](https://github.com/JimPetko/eve-online-ess-robber-intel/security).
2. Click **Report a vulnerability**, or go straight to the [new advisory form](https://github.com/JimPetko/eve-online-ess-robber-intel/security/advisories/new).
3. Describe the problem, the steps to reproduce it, and what an attacker could do with it.

The repository's [SECURITY.md](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/SECURITY.md) is the authoritative policy: scope, the email fallback, and the security model.

Do not open a public issue or pull request for a vulnerability. To reproduce a problem, run your own copy. [Development](Development#run-it-locally) explains how.

## What the site protects

The site shows modelled figures built from public ESI data, so the intel itself is not secret. Sign-in exists to control who uses the site and its server. The things worth protecting are the Accounts, their passwords and sessions, and the server.

## Security model

### Access

Every page and API route needs a signed-in Account, except `/api/health` and the sign-in routes. One access table on the server gates every route at one of four levels: public, signed in (allowed only to change the password), active, or Admin. An Account that has not yet replaced its temporary password can only change it or sign out.

Admins create Accounts and delete Robber Accounts. No one can delete an Admin through the app. The first Admin is created by a command on the server that reads the password from stdin, so no credential is in the repo or the image.

### Passwords and sessions

- Passwords are stored as scrypt hashes. Session tokens are stored as SHA-256 hashes of a random cookie token. A copy of the database yields neither passwords nor usable sessions.
- A password an Account chooses is 12 to 256 characters. It must not contain the username, and it must not be one of the 100 most common long passwords. An Admin's temporary password needs 8 characters, because it must be replaced at first sign-in.
- A session ends 30 days after sign-in, or after 7 days unused, whichever comes first.
- Changing a password signs out every other session of that Account. Deleting an Account signs it out at once.

### Guessing and load

- Ten wrong passwords for one username, or from one IP address, within 15 minutes make the server refuse further tries with 429 until the oldest leaves the window. The counts are kept in memory, so a restart clears them.
- The server hashes or checks at most 4 passwords at once, because each scrypt call holds about 32 MiB. Beyond that, sign-in, password changes, and Account creation answer 503 with `Retry-After: 1`.

### Cross-site requests

- The session cookie is `HttpOnly` and `SameSite=Strict`. It is `Secure` when the request reached the proxy over HTTPS.
- A `POST`, `PUT`, `PATCH`, or `DELETE` to `/api` whose `Origin` names another host answers 403.

### Response headers

Every response carries these headers:

- A Content-Security-Policy that allows only this origin's scripts, styles, and connections, plus `data:` images for the favicon.
- No framing, `nosniff`, `no-referrer`, and same-origin opener and resource policies.
- A Permissions-Policy that denies camera, microphone, and geolocation.
- `Cache-Control: no-store` on API responses.
- `Strict-Transport-Security: max-age=31536000` on requests that arrived over HTTPS.

### Audit log

Each of these events writes one line to the server log: a sign-in (succeeded, failed, or throttled), a password change, an Account creation or deletion, and a refused `Origin`. Each line has the form `audit {"at":…,"event":…,"username":…,"ip":…}`. No password, token, or hash is ever logged.

### Hosting

The live site sits behind Tailscale Funnel, which terminates HTTPS. The server container publishes no port, so every request passes through Funnel. The server trusts exactly one proxy for the client IP address and the protocol, so a client cannot forge `X-Forwarded-For`. [Running It](Running-It#publish-it-with-tailscale-funnel) has the details.

### ESI

The server calls only public ESI endpoints. It uses no EVE SSO and holds no EVE character tokens.
