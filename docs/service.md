# Hosting the SPART-Report service

The service keeps the results of many test runs in one place, serves their reports over HTTP and lets coding agents query them over MCP. It is optional: without it, the reporter still writes a report you can open from disk, with its own history on disk.

**The service is a container image, not an npm package.** You do not install anything with npm to host it. You run the image `ghcr.io/spartaficial/spart-report-server` next to a Postgres database and give it a volume for its files. Test projects install only `@spartaficial/spart-report`, which writes results and sends them to the service with `spart-report upload`.

How the service protects what it holds, for your IT or security team, is in the [security overview](security.md).

## 1. How the parts fit together

```
Playwright run  ──►  sparta-results/  ──►  spart-report upload  ──►  service (container)  ──►  browser
 (the reporter,      (files on disk)       (from the npm package)     │                  ──►  agent (MCP)
  npm package)                                                        ├─ Postgres: launches, tests, history, tokens
                                                                      └─ volume /data: screenshots, traces, reports
```

- **The reporter never contacts the service.** It writes the results of a run to the folder `sparta-results`. Sending them is a separate command, `spart-report upload`, which a pipeline runs after the tests.
- **The service stores two things.** Figures that are queried (launches, tests, history, projects, tokens, the audit log) go into Postgres. Everything else (the uploaded result files, attachments such as screenshots and traces, and the generated reports) goes into the volume mounted at `/data`. A backup needs both.
- **Results belong to a project.** A project is a name such as `shop` that you create once. Uploading needs a token that belongs to that project.
- **A report is built the first time someone opens it** and rebuilt when more results arrive for the same launch.

## 2. What the image needs

Whatever runs the image (Docker Compose on a virtual machine, Kubernetes, Azure Container Apps, ECS, Nomad), it needs the same five things:

| What         | Value                                                                                                                   |
| ------------ | ----------------------------------------------------------------------------------------------------------------------- |
| Image        | `ghcr.io/spartaficial/spart-report-server:<version>` for linux/amd64 and linux/arm64, or built with `deploy/Dockerfile` |
| Database     | Postgres 14 or newer, reached through `SPARTA_DATABASE_URL`. The service creates its tables itself when it starts       |
| Volume       | One writable volume at `/data`. The rest of the file system can be read-only                                            |
| Port         | `8080`, plain HTTP. Put TLS in front of it (section 4)                                                                  |
| Health check | `GET /healthz` answers `ok`. While the database is still opening it answers `503`                                       |

The image runs as the unprivileged user `node`, needs no Linux capabilities, makes no outbound connections except to Postgres and, with sign-in, to your identity provider, and writes one line of JSON per request to standard output. Settings are environment variables (section 7). Secrets among them are `SPARTA_DATABASE_URL` and `SPARTA_OIDC_CLIENT_SECRET`; pass them from your platform's secret store.

Administration commands run inside the container, because they write to the service's database directly:

```bash
<run in the container> node server.mjs admin project create shop
<run in the container> node server.mjs admin token create --project shop --scopes upload
```

With Compose that is `docker compose exec sparta node server.mjs …`, with Kubernetes `kubectl exec deploy/sparta -- node server.mjs …`. `node server.mjs --help` lists every command.

## 3. Host it with Docker Compose

`deploy/docker-compose.yml` starts the service next to a Postgres 17 database, with the service's file system read-only and without extra privileges. Take the [`deploy` folder](https://github.com/Spartaficial/spart-report-support/tree/main/deploy) of spart-report-support (`docker-compose.yml`, `docker-compose.tls.yml`, `Caddyfile` and `.env.example`) and run the commands from it, on a machine with Docker. They are the same on Windows, macOS and Linux.

1. Copy `.env.example` to `.env` (in the same folder) and set `POSTGRES_PASSWORD`. Use letters and digits only, and make it long: the password becomes part of a connection address, where characters such as `@`, `:` and `/` have a meaning of their own. Compose refuses to start without it.
2. Set `SPARTA_PUBLIC_URL` to the address people will type, for example `http://sparta.example.lan:8080`.
3. Start it:

   ```bash
   docker compose up -d
   ```

   Compose pulls the image.

4. Check that it answers: open `http://localhost:8080/healthz` in a browser, which shows `ok`.
5. Create a project and an upload token:

   ```bash
   docker compose exec sparta node server.mjs admin project create shop --name "Web shop"
   docker compose exec sparta node server.mjs admin token create --project shop --scopes upload
   ```

   The second command prints a token that starts with `spt_`. It is shown only once. It expires after 365 days; `--expires-days <n>` sets another number of days, and `--expires-days 0` makes a token that never expires.

6. Upload results as in section 5 and open `http://localhost:8080/`.

As it comes, `.env.example` starts a service for a trusted network (`SPARTA_AUTH=open-read`): everyone who can reach it reads reports without signing in, and uploading needs a token. See section 6 for the other modes, and use sign-in (`oidc`) on any network you do not fully trust.

To stop the service and keep its data: `docker compose down`. Adding `-v` also deletes the database and the data volume.

## 4. TLS

The service speaks plain HTTP on port 8080. On anything but your own machine, put TLS in front of it.

**With Caddy, from the `deploy` folder.** `deploy/docker-compose.tls.yml` adds Caddy, which obtains and renews a certificate itself, and stops publishing port 8080 on the host:

1. In `.env`, set `SPARTA_DOMAIN` to the host name people use and `SPARTA_PUBLIC_URL` to `https://` plus that name.
2. Start both files together:

   ```bash
   docker compose -f docker-compose.yml -f docker-compose.tls.yml up -d
   ```

With `SPARTA_DOMAIN=localhost`, Caddy signs the certificate with its own local authority, which browsers warn about; that is enough to try it out. `spart-report upload` and MCP clients refuse that certificate (`UNABLE_TO_GET_ISSUER_CERT_LOCALLY`) until Node.js trusts the authority: copy it out with `docker compose -f docker-compose.yml -f docker-compose.tls.yml cp caddy:/data/caddy/pki/authorities/local/root.crt ./caddy-root.crt` and set `NODE_EXTRA_CA_CERTS` to that file. A real name that points at the machine gets a certificate from Let's Encrypt, for which ports 80 and 443 must be reachable from the internet. On a network that is not, give Caddy a certificate of your own organisation instead (Caddy's `tls <cert> <key>` directive in `deploy/Caddyfile`).

Every Compose command for this deployment names both files, `down -v` included: without `-f docker-compose.tls.yml` the volumes of Caddy stay behind.

**Behind your own load balancer, ingress or gateway.** Terminate TLS there and forward to port 8080. Then set:

- `SPARTA_PUBLIC_URL` to the `https://` address. The service then marks its sign-in cookie `Secure` and sends `Strict-Transport-Security`.
- `SPARTA_TRUST_PROXY` to the number of proxies in front of the service (usually `1`). The service then takes the caller's address from `X-Forwarded-For` for its rate limits, the access log and the audit log. Leave it at `0` when nothing in front of the service sets that header, because a caller can write it too.
- A request time limit of at least 30 minutes for `/api/v1/projects/*/blobs/*`, where uploads of up to 512 MB arrive.

## 5. Send the results of a test run

Add the reporter to your Playwright configuration once:

```ts
// playwright.config.ts
export default defineConfig({
	reporter: [["list"], ["@spartaficial/spart-report"]],
});
```

After each run, upload the results folder. Keep the token in the variable `SPARTA_TOKEN`:

```bash
# bash
SPARTA_TOKEN=spt_… npx spart-report upload sparta-results --server https://sparta.example.com --project shop
```

```powershell
# PowerShell
$env:SPARTA_TOKEN = "spt_…"; npx spart-report upload sparta-results --server https://sparta.example.com --project shop
```

- The folder defaults to `sparta-results`, so it can be left out.
- `--server` and `--project` can also come from the variables `SPARTA_SERVER` and `SPARTA_PROJECT`.
- Keep the token in `SPARTA_TOKEN` and not on the command line, so it does not end up in shell history. In a pipeline, store it as a secret.
- The project must exist before the first upload.
- Uploading the same results twice changes nothing, so a failed upload can simply be repeated. Attachments the service already has are not sent again.

**Test runs.** Results that belong together form one test run, which is what you open as a report. In configuration, on the command line and in the API a test run is called a _launch_. In a pipeline it is derived from the repository, the run number and the attempt, so the shards of one pipeline run join one test run when each of them uploads. A run on your own machine becomes a test run of its own. To group results yourself, give them the same value in the reporter option `launch` or the variable `SPARTA_LAUNCH`; that value is then also the name the pages show.

**Environment and branch.** Both come from the reporter, not from the service: see "Naming the environment" and "Branch and commit" in [Usage](usage.md).

Pipeline examples are in [CI recipes](ci.md).

What the pages show:

- **Projects**: every project by its name, with its newest test run: the result, the counts, the environment, the branch and how many test runs there are.
- **A project**: its test runs, newest first, 50 to a page. Each has a name for people ("Local run", "GitHub Actions run #77", or the name given in the reporter option `launch`), where it came from, its outcomes, the environment and the branch. The list can be narrowed by environment, branch and result; the filters are part of the address, so a filtered list can be shared.
- **A report**: the top bar leads back to the project and to the list of projects.

## 6. Who can read and who can upload

The variable `SPARTA_AUTH` sets this for the whole service.

| `SPARTA_AUTH`                  | Open reports in a browser            | Read through the API                | MCP (`/mcp`)   | Upload                          | Create projects and tokens                          |
| ------------------------------ | ------------------------------------ | ----------------------------------- | -------------- | ------------------------------- | --------------------------------------------------- |
| `open-read`                    | Everyone who can reach the service   | Everyone who can reach the service  | A `read` token | A token with the `upload` scope | Only with `node server.mjs admin` in the container  |
| `tokens` (when nothing is set) | Not possible                         | A token with the `read` scope       | A `read` token | A token with the `upload` scope | Only with `node server.mjs admin` in the container  |
| `oidc` (when an issuer is set) | People who signed in and have a role | Signed-in people, or a `read` token | A `read` token | A token with the `upload` scope | Service administrators, and `node server.mjs admin` |
| `none`                         | Everyone                             | Everyone                            | A `read` token | Everyone                        | Everyone                                            |

- **`open-read` is meant for a service on a network you trust.** Anyone who can reach the address can read every report of every project, including attachments. Do not use it on a service that is reachable from the internet. The service prints a warning when it starts in this mode.
- **`none` makes every caller an administrator.** It exists for trials on one machine, and the service refuses to start with it unless it listens on `127.0.0.1` only.
- **`tokens` has no way to open a report in a browser**, because a browser cannot send a token by itself. It suits a service that only scripts and agents read.
- **`oidc`** signs people in through an OpenID Connect provider (with PKCE, state and nonce) and gives each person a role per project: viewer, maintainer or admin. Set `SPARTA_OIDC_ISSUER` and `SPARTA_OIDC_CLIENT_ID`, and register `<SPARTA_PUBLIC_URL>/auth/callback` as the redirect address at the provider. This has been tested against a stand-in provider only.

A token belongs to one project and has the scope `upload`, `read` or both. It expires after 365 days unless it was created with another `--expires-days`. Create a `read` token for scripts and agents, list the tokens of a project with their ids (never their secrets), and revoke one by its id:

```bash
docker compose exec sparta node server.mjs admin token create --project shop --scopes read --name dashboard
docker compose exec sparta node server.mjs admin token list --project shop
docker compose exec sparta node server.mjs admin token revoke <token id> --project shop
```

**Guessing is slowed down.** One address may send 20 refused tokens in 15 minutes; after that every token from it is refused with `429` until the 15 minutes are over. `spart-report upload` then says how long to wait. Sign-in requests are limited to 30 a minute per address. The counts are kept in memory, per instance of the service. On Docker Desktop (Windows and macOS) every caller reaches the containers from one address of Docker's own network, so there all callers share one count: a pipeline with a wrong token can hold up the uploads of the others for 15 minutes. On a Linux host the callers' own addresses arrive.

**Traces.** A report served by the service does not carry Playwright's trace viewer, although a report generated to a folder does. The trace viewer draws what a trace recorded of the pages under test, on the address it is served from; on the service that address also holds people's sign-in and the API, and a trace is something anyone with an upload token can send. "Open trace" opens the trace in Playwright's hosted viewer, trace.playwright.dev, on Microsoft's address instead: the browser hands the trace over and does not upload it. `SPARTA_HOSTED_TRACE_VIEWER=off` leaves that out, for a network without internet access or one that does not allow the site; a trace is then a download, with the command that opens it.

**Quality gates.** A project of the service has no gate settings, so a served report shows no gate result.

**Limitation.** A launch from a pipeline is shown as "open" until someone closes it, because more shards or pipelines may still add to it; a run from your own machine is closed at once. Closing a launch on the service needs the maintainer role, which only signed-in people have, so with `open-read` or `tokens` launches from pipelines stay "open".

## 7. Agents: the MCP endpoint

The service offers read-only tools for coding agents at `/mcp`, over MCP's streamable HTTP transport: the causes of the failures of a launch, the context of one failure, test and step details, polling, hotspots, flaky tests, regressions and a comparison of two launches. No tool can change data.

- **Only a token with the `read` scope gets in**, in every mode, `open-read` included. The token decides the project the tools see; a token of one project never sees another.
- **Every tool call is recorded** in the audit log as `mcp.call`, with the tool's name and the caller's address.
- **Answers are capped** at about 24 KB, and lists are paged.
- `SPARTA_MCP=off` turns the endpoint off.

Configuration for an agent that connects to MCP servers over HTTP, with the token in an environment variable of the agent's machine:

```json
{
	"mcpServers": {
		"sparta": {
			"type": "http",
			"url": "https://sparta.example.com/mcp",
			"headers": { "Authorization": "Bearer ${SPARTA_READ_TOKEN}" }
		}
	}
}
```

An agent on the machine where the tests ran does not need the service: every report has `failures.md` and `failures.json` next to it, and `spart-report query causes` and `query failure` answer the same questions from the results on disk ([Usage](usage.md), section 6).

## 8. Settings

The service reads these variables when it starts. A variable that is set but empty counts as not set.

| Variable                                          | Default                                   | Purpose                                                                                                             |
| ------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `SPARTA_AUTH`                                     | `oidc` with an issuer, otherwise `tokens` | Who can read and upload; see section 6                                                                              |
| `SPARTA_DATABASE_URL`                             | none                                      | `postgres://user:password@host:5432/database`. Without it the service uses SQLite files in `/data`                  |
| `SPARTA_DATA_DIR`                                 | `/data` in the image                      | Folder for uploaded results, attachments and generated reports                                                      |
| `SPARTA_HOST`                                     | `0.0.0.0` in the image                    | Address to listen on                                                                                                |
| `SPARTA_PORT`                                     | `8080`                                    | Port to listen on                                                                                                   |
| `SPARTA_PUBLIC_URL`                               | `http://<host>:<port>`                    | The address people type to reach the service. Required behind a proxy and for sign-in                               |
| `SPARTA_TRUST_PROXY`                              | `0`                                       | Number of reverse proxies in front of the service; with 1 or more the caller's address comes from `X-Forwarded-For` |
| `SPARTA_RETENTION_DAYS`                           | none: nothing is deleted                  | Delete launches older than this, with the attachments nothing else uses. Runs every six hours                       |
| `SPARTA_HISTORY_DEPTH`                            | `30`                                      | How many comparable test runs the history of a report looks back on, 2 to 100                                       |
| `SPARTA_ACCESS_LOG`                               | on                                        | `off`: no line per request on standard output                                                                       |
| `SPARTA_HOSTED_TRACE_VIEWER`                      | on                                        | `off`: reports do not offer trace.playwright.dev to open a trace                                                    |
| `SPARTA_MCP`                                      | on                                        | `off`: no MCP endpoint at `/mcp`                                                                                    |
| `SPARTA_OIDC_ISSUER`, `SPARTA_OIDC_CLIENT_ID`     | none                                      | The OpenID Connect provider; both are needed for `oidc`                                                             |
| `SPARTA_OIDC_CLIENT_SECRET`, `SPARTA_OIDC_SCOPES` | none, `openid profile email`              | Optional                                                                                                            |
| `SPARTA_ADMINS`                                   | none                                      | Comma-separated email addresses (or subject ids) of service administrators (`oidc` only)                            |
| `SPARTA_DEFAULT_ROLE`                             | none                                      | `viewer` or `maintainer`: the role every signed-in person gets in every project (`oidc` only)                       |

`node server.mjs start` also accepts `--port`, `--host` and `--data`, which take precedence. The Compose files add `POSTGRES_PASSWORD`, `SPARTA_HOST_PORT` (the port on the Docker machine that leads to the service), `SPARTA_VERSION` (the image version) and `SPARTA_DOMAIN` (for TLS).

Limits that cannot be changed by a setting: one attachment 512 MB, one event file 64 MB, a whole request 30 minutes, the headers of a request 30 seconds. Uploads that were started but never finished are deleted a day after their last file arrived.

## 9. Data, backups and upgrades

- **Postgres** holds one schema for the service itself (`sparta_control`: projects, tokens, people, audit log) and one per project (`p_<project>`).
- **The data volume** holds the uploaded results and attachments per project and the generated reports. With Compose it is the volume `sparta-data`; the database is the volume `sparta-db`.
- **Back up both together.** The database refers to attachments in the data volume. Generated reports (`reports/` in the data volume) can be left out: they are rebuilt when opened.
- **Tables are created and updated when the service starts.** There is no separate migration step. A service refuses to open data written by a newer version, so going back to an older version needs a backup from before the upgrade.

**Backup with Compose.** From the `deploy` folder. The database first, then the data volume, through a throwaway container that writes into the current folder. On Windows, run these in PowerShell: Git Bash turns the paths inside the containers (`/tmp/…`, `/backup/…`) into Windows paths, unless `MSYS_NO_PATHCONV=1` is set.

```bash
docker compose exec -T db pg_dump -U sparta --format=custom --file=/tmp/sparta.dump sparta
docker compose cp db:/tmp/sparta.dump ./sparta.dump
docker compose run --rm --no-deps -v "./:/backup" --entrypoint tar sparta -czf /backup/sparta-data.tgz -C /data .
```

**Restore with Compose**, into a fresh deployment, with the service stopped:

```bash
docker compose up -d db
docker compose cp ./sparta.dump db:/tmp/sparta.dump
docker compose exec -T db pg_restore -U sparta --dbname=sparta --clean --if-exists /tmp/sparta.dump
docker compose run --rm --no-deps -v "./:/backup" --entrypoint tar sparta -xzf /backup/sparta-data.tgz -C /data
docker compose up -d
```

**To upgrade with Compose:** set `SPARTA_VERSION` in `.env` to the new version (or leave it at `latest`), then `docker compose pull` and `docker compose up -d`. Make a backup first.

## 10. Reading results from scripts

The API answers JSON under `/api/v1`. Send a `read` token as `Authorization: Bearer spt_…`; with `open-read` no token is needed for these.

| Address                                                        | Answer                                                      |
| -------------------------------------------------------------- | ----------------------------------------------------------- |
| `GET /api/v1/projects`                                         | The projects the caller can see                             |
| `GET /api/v1/projects/<project>/launches`                      | Launches, newest first, each with the address of its report |
| `GET /api/v1/projects/<project>/launches?limit=<n>&cursor=<c>` | The next page: pass the `nextCursor` of the previous answer |
| `GET /api/v1/projects/<project>/launches/<id>`                 | One launch                                                  |
| `GET /api/v1/projects/<project>/hotspots?launch=<key>`         | Where the time of a launch went, per call site              |
| `GET /api/v1/projects/<project>/tests/<test id>`               | History of one test                                         |
| `GET /api/v1/projects/<project>/compare?base=<key>&head=<key>` | Differences between two launches                            |
| `GET /healthz`                                                 | `ok`, without a token                                       |

Each launch carries `label` (the name the pages show), `provider`, `pipelineRef` and `pipelineUrl` next to its counts. The older `before=<time>` with `nextBefore` still works, but it can skip launches that started in the same millisecond as the last one of a page; `cursor` does not. A `cursor` that cannot be read is refused with `400`.
