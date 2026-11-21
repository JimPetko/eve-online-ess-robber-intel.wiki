This page is for whoever hosts the site. The live site runs on a home server in Docker and reaches the internet through a Tailscale Funnel container. A Windows service is an alternative for running it on one PC. A separate container recalibrates the bounty figures each month.

The full runbooks are in the repository:

- [ops/home-server/README.md](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/ops/home-server/README.md)
- [ops/windows-service/README.md](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/ops/windows-service/README.md)
- [ops/calibration/README.md](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/ops/calibration/README.md)

## Configuration

The server reads these environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `3000` | Port to listen on. The Docker image uses 3917. |
| `HOST` | `127.0.0.1` | Address to bind. |
| `DB_PATH` | `data/ess-robber-intel.sqlite` | The SQLite file. The server creates its folder. |
| `TRUST_PROXY` | unset | Set to `1` when one HTTPS reverse proxy sits directly in front. The server then trusts only the last `X-Forwarded-For` and `X-Forwarded-Proto` entry. A chain of proxies is not supported. |

If you run your own copy, put your own contact in `CONTACT` in [`src/server/config.ts`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/src/server/config.ts). The server sends it to ESI in its `User-Agent`.

## Home server with Docker

The host needs Docker with Compose. It needs no Node and no GitHub access, because `deploy.sh` ships the code over SSH.

### Deploy or update

From a clean checkout of `main`, in Git Bash or any POSIX shell:

```sh
git pull
ops/home-server/deploy.sh user@host
```

`deploy.sh` does these steps:

1. It copies `git archive HEAD` over SSH into `~/ess-robber-intel` on the host, replacing the previous copy. It writes the deployed commit to `~/ess-robber-intel/DEPLOYED_COMMIT`.
2. It builds the image on the host with `docker compose build --pull`.
3. It restarts the containers.
4. It waits for `/api/health` to answer.

| Option | Use |
|---|---|
| `--dir DIR` | Install folder on the host. The default is `~/ess-robber-intel`. Quote a `~` path, as in `--dir '~/foo'`, so the host expands it. |
| `--seed-db FILE` | Load history into an empty data volume. The option is ignored once the volume has a database. |
| `--allow-any-branch` | Deploy a branch other than `main`, or a checkout with uncommitted changes. |

The script asks for the SSH password up to three times. Set up key authentication with `ssh-copy-id` to skip the prompts.

### Carry history over from another install

Copy a live database with SQLite's backup API, not a raw file copy. A raw copy of a database in WAL mode can miss its last writes.

```sh
node -e 'require("node:sqlite").backup(new (require("node:sqlite").DatabaseSync)(process.argv[1], { readOnly: true }), process.argv[2])' \
	path/to/ess-robber-intel.sqlite seed.sqlite
ops/home-server/deploy.sh user@host --seed-db seed.sqlite
```

### Create the first Admin

Every page needs a signed-in Account, so create the first Admin on the host once, after the first deploy. The command reads the password from stdin, so the password is not in the repo, the image, or the shell history. The leading space keeps the line out of bash history.

```sh
cd ~/ess-robber-intel/ops/home-server
 echo 'temporary-password' | docker compose exec -T server node dist/server/accounts-cli.js create-admin "<admin name>"
```

The Admin must choose a new password at first sign-in. After that, the Admin creates every other Account in the browser. See [Accounts and Sign-in](Accounts-and-Sign-in#for-admins).

Outside Docker, run the npm script with `DB_PATH` set to the database the server uses:

```sh
echo 'temporary-password' | npm run accounts:create-admin -- "<admin name>"
```

### Publish it with Tailscale Funnel

The `tailscale` service in [`ops/home-server/docker-compose.yml`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/ops/home-server/docker-compose.yml) joins your tailnet as its own machine, `ess-robber-intel`. It publishes the server through Funnel at https://ess-robber-intel.tail719253.ts.net.

- Funnel terminates HTTPS with a certificate that Tailscale renews.
- The router needs no port forwarding, and the home IP address stays hidden.
- The `server` service publishes no port. The only way in is through Funnel.

To set it up once:

1. In the Tailscale admin console, allow HTTPS certificates and Funnel for your tailnet's members. If they are off, `tailscale funnel` on any machine prints the approval link.
2. Deploy. On its first start, the `tailscale` service has no identity, so it logs a sign-in link. Print the link:

   ```sh
   docker compose logs tailscale | grep -o 'https://login.tailscale.com/[^ ]*'
   ```

3. Open the link while you are signed in to Tailscale to add the `ess-robber-intel` machine. The machine keeps its identity in the `ess-robber-intel_ts-state` volume, so you do this only once.

For an unattended first start, put a one-off auth key in `ops/home-server/.env` on the host as `TS_AUTHKEY=tskey-auth-...`. Create the key in the admin console under **Settings > Keys**, neither reusable nor ephemeral. `deploy.sh` keeps that file across redeploys.

[`tailscale-serve.json`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/ops/home-server/tailscale-serve.json) holds the Funnel config. Check it with `docker compose exec tailscale tailscale funnel status`. To take the site offline, run `docker compose stop tailscale`.

`TRUST_PROXY=1` is the Compose default. It tells the server to trust exactly one proxy, the `tailscale` service. The session cookie is then marked `Secure`, and the sign-in throttle counts each client's own IP address. Do not publish the `server` port. A client that reached it directly could forge `X-Forwarded-For`.

### Behind another proxy

If you put Caddy, nginx, or Cloudflare Tunnel in front instead, the proxy must pass the public host on, as `Host` or `X-Forwarded-Host`. Otherwise the server's `Origin` check refuses every sign-in from a browser. Caddy and Cloudflare Tunnel pass it by default. nginx needs `proxy_set_header Host $host;`. Serve the site over HTTPS before you publish it.

### Day-to-day commands on the host

```sh
cd ~/ess-robber-intel/ops/home-server
docker compose ps                              # are both services healthy?
docker compose logs -f server                  # hourly poll lines
docker compose logs server | grep '^audit '    # sign-ins, password changes, Account changes
docker compose down                            # stop; data stays in the ess-robber-intel_ess-data volume
```

- The Compose project is `ess-robber-intel`. The database is `/data/ess-robber-intel.sqlite` in the `ess-robber-intel_ess-data` volume.
- The container runs as the image's `node` user and restarts unless you stop it.
- `docker stop` sends SIGTERM. The server then gets up to 10 seconds to finish a sync, inside the 15-second stop grace period.
- The server is not reachable on the LAN or on the host directly. Use the public URL.

### What to expect on first start

1. The server runs a full universe sync: every Region, Constellation, and System, plus the sovereignty map. This takes a minute or two.
2. The first kills poll follows, and the Region view fills in.
3. Every System is Warming Up until three hourly pulls are stored, about two to three hours after the first start.
4. A previous ceiling appears after the second pull. Surges need a previous ceiling that is past Warming Up too, so they appear from the fourth pull.

A gap in pulls puts Systems back in Warming Up until three consecutive hours are stored again. The universe sync repeats daily. History is kept for 30 days and survives a restart.

## Windows service

The Windows service `EssRobberIntel` runs the server on one PC. It starts with Windows and keeps polling ESI when no one is signed in to Windows.

From a clean checkout of `main`, in a normal PowerShell that is not elevated:

```powershell
git pull
powershell -ExecutionPolicy Bypass -File ops\windows-service\install.ps1
```

The script runs `npm ci` and `npm run build` as you. It installs [NSSM](https://nssm.cc) with winget if NSSM is missing, then asks for elevation (UAC) to deploy. Run it again after each pull to redeploy. Data is kept.

| What | Where |
|---|---|
| App, read-only to the service | `C:\Program Files\ess-robber-intel` |
| Database | `C:\ProgramData\ess-robber-intel\data\ess-robber-intel.sqlite` |
| Server log, rotated at service start once over 10 MB | `C:\ProgramData\ess-robber-intel\logs\server.log` |
| Last install log | `C:\ProgramData\ess-robber-intel\logs\install.log` |

- The UI is at http://127.0.0.1:3917. Change the port and address with `-Port` and `-BindHost`.
- The service serves plain HTTP. Before you bind it beyond localhost, put an HTTPS proxy in front. Over plain HTTP, passwords and session cookies cross the network readable.
- The service runs as its own virtual account, `NT SERVICE\EssRobberIntel`, which can write only to the ProgramData folder.
- NSSM restarts the service 10 seconds after a crash.
- Create the first Admin with `npm run accounts:create-admin`, with `DB_PATH` set to the ProgramData database.

Manage it with these commands:

```powershell
Get-Service EssRobberIntel
Restart-Service EssRobberIntel          # elevated
Get-Content C:\ProgramData\ess-robber-intel\logs\server.log -Tail 50 -Wait
```

To uninstall, run one of these in an elevated PowerShell:

```powershell
ops\windows-service\uninstall.ps1              # keeps the database and logs
ops\windows-service\uninstall.ps1 -RemoveData  # deletes them too
```

## Monthly calibration

ISK per NPC kill must be recalibrated each month from CCP's new Monthly Economic Report (MER). [How the Numbers Work](How-the-Numbers-Work#monthly-calibration-from-the-mer) explains the method.

### By hand

After CCP publishes the MER for a month, run the script with that month:

```sh
node scripts/calibrate-bounties.mjs 2026-11
```

The script downloads about 70 MB, rewrites `src/domain/isk-per-npc-kill.generated.ts`, and prints the table. Commit the file through a PR.

### Unattended

The container in [`ops/calibration`](https://github.com/JimPetko/eve-online-ess-robber-intel/blob/main/ops/calibration/README.md) runs `run-calibration.sh` daily at 15:00 UTC on days 5 to 28 of each month. Each run works on the previous calendar month:

1. It exits early if a `calibration/<month>` PR is already merged, or if `main` already has that month.
2. It runs the calibration script on a cached checkout of `main`. If CCP has not published the MER yet, it exits 0, and the next day's run tries again.
3. It pushes `calibration/<month>`, opens a PR labelled `no-tests-needed`, waits up to 20 minutes for the checks, and merges with `node scripts/merge-pr.mjs`. If a check fails, it leaves the PR open, and every later run fails until a human fixes, merges, or closes the PR.
4. If `PLANE_API_KEY` is set, it creates or updates a Plane work item for the month.

To set it up on the home server, run:

```sh
git clone https://github.com/JimPetko/eve-online-ess-robber-intel.git && cd eve-online-ess-robber-intel/ops/calibration
./setup.sh
docker compose logs -f calibration
```

`setup.sh` asks for a fine-grained GitHub token and the Plane API key without echoing them. It writes `.env` with mode 600, builds the image, and offers a dry run. `.env.example` lists the permissions the token needs.

```sh
docker compose run --rm calibration run-calibration.sh --dry-run          # everything except push, PR, merge, and Plane writes
docker compose run --rm calibration run-calibration.sh --month 2026-11    # one month, for real
```

To change the schedule, set `CALIBRATION_CRON` in `.env` to a five-field cron expression in UTC. Then run `docker compose up -d`.
