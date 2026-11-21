This page is for anyone who changes the code. Read [GLOSSARY.md](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/GLOSSARY.md) first. Code, tests, docs, and PRs use its terms and avoid the words it lists under _Avoid_.

## Stack

- TypeScript throughout, on Node 24 or later.
- The server is Fastify. It stores everything in SQLite through Node's built-in `node:sqlite`.
- The UI is React 19, built with Vite.
- Tests run on Vitest, with Testing Library and jsdom for the UI.

The code is in three folders:

| Folder | Holds |
|---|---|
| [`src/domain`](https://github.com/JimPetko/eve-online-ess-robber-intel/tree/main/src/domain) | The model and the API types, shared by the server and the UI. `region-view.ts` and `accounts.ts` are the API contract. `bounty-assumptions.ts` holds every Bounty Assumption. |
| [`src/server`](https://github.com/JimPetko/eve-online-ess-robber-intel/tree/main/src/server) | The API, the ESI client and poller, the SQLite store, and sign-in. |
| [`src/web`](https://github.com/JimPetko/eve-online-ess-robber-intel/tree/main/src/web) | The React UI. |

The design is in [docs/DESIGN.md](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/docs/DESIGN.md). Decision records are in [docs/adr](https://github.com/JimPetko/eve-online-ess-robber-intel/tree/main/docs/adr), and research notes are in [docs/research](https://github.com/JimPetko/eve-online-ess-robber-intel/tree/main/docs/research).

## Run it locally

Install the dependencies:

```sh
npm ci
```

To develop, run the API and the Vite dev server together:

```sh
npm run dev
```

Open http://localhost:5173. Vite proxies `/api` to the API on port 3000, and both reload on change.

The local database starts with no Accounts. Create an Admin before you sign in. The `accounts:create-admin` script runs the built CLI, so build once first:

```sh
npm run build
echo 'temporary-password' | npm run accounts:create-admin -- "<admin name>"
```

To run in production mode, build and start one server for the UI and the API:

```sh
npm run build
npm start
```

Open http://127.0.0.1:3000. The server serves the built UI from `dist/web`, so run `npm run build` again and restart after any change.

## Scripts

| Script | Does |
|---|---|
| `npm run dev` | Runs the API with `node --watch` plus the Vite dev server. |
| `npm run build` | Compiles the server to `dist/server` and the UI to `dist/web`. |
| `npm start` | Runs the built server. |
| `npm test` | Runs the Vitest suite. |
| `npm run typecheck` | Type-checks every project. |
| `npm run lint` | Runs ESLint. |
| `npm run sync:universe` | Runs one universe sync against `DB_PATH`, prints a JSON summary, and exits non-zero on failure. |
| `npm run accounts:create-admin -- "<name>"` | Creates an Admin. Reads the temporary password from stdin. |
| `node scripts/calibrate-bounties.mjs <YYYY-MM>` | Recalibrates ISK per NPC kill from that month's MER. See [Running It](Running-It#monthly-calibration). |
| `node scripts/merge-pr.mjs <pr-number>` | Merges a PR after checking it. See [Merging](#merging). |

## Tests ship with every behaviour change

- Every behaviour change ships with tests.
- Each test asserts what a user or caller observes, such as an API response or rendered text, not internal calls.
- CI's `tests-required` job fails a PR that changes code under `src/` without changing a `*.test.ts` or `*.test.tsx` file.
- Add the `no-tests-needed` label only for docs, CSS-only changes, or a pure refactor that existing tests already cover. Say why in the PR body.

## CI

[`.github/workflows/ci.yml`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/.github/workflows/ci.yml) runs on every pull request and on every push to `main`. It has three jobs:

| Job | Runs |
|---|---|
| `check` | `npm ci`, then typecheck, lint, test, and build. |
| `docker` | Builds the server image, starts it, and waits for `/api/health` to answer. |
| `tests-required` | On pull requests only. Runs [`scripts/tests-required.mjs`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/scripts/tests-required.mjs) on the PR's diff. The `no-tests-needed` label waives it. |

## Merging

Branch protection on `main` requires `check`, `docker`, and `tests-required` to pass. It applies to admins too, and it blocks force pushes and branch deletion.

Merge only with the merge script. Never run `gh pr merge` or use the merge button.

```sh
node scripts/merge-pr.mjs <pr-number>
```

[`scripts/merge-pr.mjs`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/scripts/merge-pr.mjs) refuses to merge when any of these is true:

- The PR is a draft.
- GitHub does not report the PR as mergeable.
- Any check on the head commit is pending or failed.
- `check` or `tests-required` has not run on the head commit.

Otherwise it squash-merges that exact head commit and deletes the branch. If someone pushes after the script checked the PR, GitHub refuses the merge.

## Plane

Work items live in a self-hosted Plane instance, in project `ESS`. Keep each work item's status in step with its PR: In Progress while the PR is open, Done after it merges. The monthly calibration job updates its own work item. Keep Plane tokens and other secrets out of the repo.

## ESI etiquette

The scheduled poller is the only code that calls ESI. Browsers call only this site's API.

- Every request sends `User-Agent: ess-robber-intel/<version> (<contact>)`. If you run your own copy, put your own contact in `CONTACT` in [`src/server/config.ts`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/src/server/config.ts).
- The kills poll waits for the `Expires` time of the previous response, plus up to 30 seconds, before it asks again.
- The client sends at most 20 requests at once. It pauses all requests when `X-ESI-Error-Limit-Remain` drops to 20 or below. On a 420 or 429, it waits for `Retry-After`. It retries 5xx errors with backoff.

## API

All responses are JSON. Every route except `/api/health` and the session routes needs a signed-in Account whose password has been changed. Otherwise the route answers 401 `signInRequired` or 403 `passwordChangeRequired`.

| Endpoint | Returns |
|---|---|
| `GET /api/health` | `{ "ok": true }`. Needs no Account. |
| `GET /api/session` | The caller's session: `signedOut`, `mustChangePassword`, or `active`, with the Account. |
| `POST /api/session` | Signs in with `{ username, password }` and sets the session cookie. Too many failures answer 429. |
| `DELETE /api/session` | Signs out. |
| `POST /api/session/password` | Replaces the password with `{ currentPassword, newPassword }` and signs out every other session. |
| `GET /api/accounts`, `POST /api/accounts`, `DELETE /api/accounts/:id` | Admins only. Lists, creates (with a temporary password), and deletes Accounts. Deleting an Admin answers 403. |
| `GET /api/regions` | Regions with at least one sov-held nullsec System, by name. |
| `GET /api/regions/:id` | One Region: sync status, Constellations, and per System the Main Bank Ceiling, previous ceiling, Robber Take, and Ratting Activity. An id that is not a whole number answers 400. An unknown Region, or one without sov-held nullsec, answers 404. |
