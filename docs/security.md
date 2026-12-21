# Security overview

For IT and security teams who decide whether the SPART-Report service may run in their environment. It describes what the service is, what it stores, who can reach what, and what it does not do yet. How to host it is in [Hosting the service](service.md); how to report a vulnerability is in [SECURITY.md](https://github.com/Spartaficial/spart-report-support/blob/main/SECURITY.md).

## 1. What runs where

| Part                                                       | Where it runs                                            | What it does                                                                                       |
| ---------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Reporter (npm `@spartaficial/spart-report`)                | Inside the Playwright test process, in CI or on a laptop | Writes the results of a run to files on disk. Makes no network connection                          |
| `spart-report upload` (same npm package)                   | In CI, after the tests                                   | Sends the result files to the service over HTTPS with a project token                              |
| Service (image `ghcr.io/spartaficial/spart-report-server`) | Your container platform                                  | Stores results, serves reports to browsers, answers the API and the MCP endpoint                   |
| Postgres                                                   | Next to the service, or your managed Postgres            | Holds projects, tokens, people, sessions, the audit log, and the queried figures of every test run |

The npm package has no runtime dependencies and contains no service code; this is checked on every change. The service image contains one bundled program, the report's user interface and Node.js; no package manager.

## 2. Network

- **Inbound:** one port, `8080`, plain HTTP. TLS is terminated in front of it (Caddy from `deploy/docker-compose.tls.yml`, or your own load balancer).
- **Outbound:** Postgres; and, only with sign-in enabled, your OpenID Connect provider. Nothing else. There is no telemetry, no update check and no call to any model or AI service. Neither the reporter nor the service sends results anywhere except where `spart-report upload` is pointed.
- **In the reader's browser:** a report offers to open a Playwright trace in trace.playwright.dev, Playwright's trace viewer hosted by Microsoft. Only when someone clicks "Open trace" does the browser load that site in a new tab and post the trace to it, to that origin only. The trace is not uploaded, but the tab keeps a link back to the report (the viewer answers through `window.opener`). `SPARTA_HOSTED_TRACE_VIEWER=off` on the service, and `--no-hosted-trace-viewer` or `hostedTraceViewer: false` for generated reports, take the offer away.
- **Postgres** needs no published port; in the Compose example only the service reaches it.

## 3. What is stored

- Test titles, step titles, error messages, timings and outcomes; the CI variables that identify a pipeline run (repository, branch, commit, run number).
- Attachments the tests made: screenshots, videos, traces, HTTP payloads, logs. These can contain data from the systems under test.
- Before anything is written, the **reporter redacts** known secret shapes in text: authorization headers, bearer tokens, cookies, password and key fields, passwords in addresses, signed-URL parameters and JWTs, plus any patterns the user adds. Redaction happens on the machine that runs the tests. The service stores what it receives as it is, so data that the tests attach and that is not of a known secret shape reaches the service.
- **Retention:** `SPARTA_RETENTION_DAYS` deletes launches older than that, with the attachments nothing else uses (180 days in the Compose example; off when not set). The audit log is not subject to retention.

## 4. Who can do what

| Caller                   | How it authenticates                                                                              | What it can do                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Pipeline                 | Project token with scope `upload`                                                                 | Upload results to its own project                                          |
| Script, dashboard, agent | Project token with scope `read`                                                                   | Read its own project through the API and the MCP endpoint                  |
| Person                   | OpenID Connect sign-in (`SPARTA_AUTH=oidc`), with a role per project: viewer, maintainer or admin | Read; maintainers also close launches; admins also manage tokens and roles |
| Service administrator    | Listed in `SPARTA_ADMINS`, by email address or subject id                                         | Everything, in every project                                               |
| Operator                 | `node server.mjs admin …` inside the container                                                    | Create projects and tokens, revoke tokens                                  |

- **Tokens** are 32 random bytes, prefixed `spt_`. Only their SHA-256 is stored; the token itself is shown once. They are compared in constant time, belong to one project, can be revoked, and expire after 365 days unless created otherwise. A token can never administer.
- **Sessions** for people are server-side: the cookie holds 32 random bytes, the database their SHA-256. The cookie is `HttpOnly`, `SameSite=Lax`, and `Secure` when the service is reached over https. Sessions last 12 hours.
- **Sign-in** uses the authorization code flow with PKCE (S256), state and nonce. Each state can be used once and only within 10 minutes. The return address after sign-in must be a path on the service itself.
- **Requests that change something** from a signed-in browser must come from the service's own pages (`Origin` or `Sec-Fetch-Site` is checked).
- **"Not yours" and "does not exist" give the same answer**, so project names cannot be probed.
- **Modes without sign-in.** `SPARTA_AUTH=open-read` lets everyone who can reach the service read every project; it is meant for a trusted network, and the service warns when it starts with it. `SPARTA_AUTH=none` makes every caller an administrator; the service refuses to start with it unless it listens on `127.0.0.1` only. The MCP endpoint always needs a read token, in every mode.

## 5. Protections in the service

| Threat                               | Protection                                                                                                                                                                                          |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Guessing tokens                      | 20 refused tokens per address per 15 minutes, then `429` for the rest of the window. Tokens have 256 bits of randomness                                                                             |
| Flooding sign-in                     | 30 sign-in requests per address per minute                                                                                                                                                          |
| Script in test output (XSS)          | Text is rendered as text. HTML attachments render only in a sandboxed frame. Pages have a Content Security Policy without inline scripts; attachments are served with `sandbox; default-src 'none'` |
| Clickjacking                         | `frame-ancestors 'none'` and `X-Frame-Options: DENY`                                                                                                                                                |
| Downgrade to http                    | `Strict-Transport-Security` when the service is reached over https                                                                                                                                  |
| MIME sniffing                        | `X-Content-Type-Options: nosniff` on every answer                                                                                                                                                   |
| Path traversal                       | Every file address is resolved against its root and refused when it leaves it; names of stored files are content hashes or match strict patterns                                                    |
| Tampered uploads                     | An attachment must hash to its own address or it is refused                                                                                                                                         |
| Oversized or compressed bombs        | 512 MB per attachment and 64 MB per event file, also after decompression; 2 MB per JSON body; headers within 30 seconds, a request within 30 minutes                                                |
| SQL injection                        | Every value is a bound parameter. Schema names are checked against a pattern                                                                                                                        |
| Abandoned uploads filling the disk   | Deleted a day after their last file                                                                                                                                                                 |
| Prompt injection through test output | The MCP tools are read-only and return test text as JSON data, labelled as untrusted                                                                                                                |

## 6. Logging and audit

- **Access log:** one JSON line per request on standard output: time, method, path (never the query string, which can hold a sign-in code), status, duration and the caller's address. `SPARTA_ACCESS_LOG=off` turns it off.
- **Audit log** in the database, with actor, action, project, details and the caller's address: projects created, tokens created and revoked, roles set, results imported, launches closed and pruned, reports opened, sign-ins (also failed ones), sign-outs and every MCP tool call. Service administrators read it at `/api/v1/audit`, project admins at `/api/v1/projects/<project>/audit`.
- **Errors:** internal errors are written to standard error with their stack; the caller gets a plain message. A failed sign-in shows no details from the provider to the browser.
- **Secrets** are never written to either log. Behind a proxy, set `SPARTA_TRUST_PROXY` so the logs show the caller's address and not the proxy's.

## 7. Container and supply chain

- The image is based on `node:24-alpine`, pinned by digest, and runs as the unprivileged user `node`. npm, npx, corepack and yarn are removed from it.
- It works with a read-only root file system, no Linux capabilities and `no-new-privileges`; the Compose example runs it that way. It writes only to `/data`.
- Its libraries (the Postgres driver, the OpenID Connect client, the MCP library) are bundled at build time from `package-lock.json`; the image installs no npm packages when it starts or is built. When it is built it takes the latest fixes of its Alpine packages.
- Every change runs CodeQL (security-extended queries), `npm audit` and a Trivy scan of the image that fails on fixable high and critical findings. Trivy sees the image's operating system packages but not the libraries bundled into `server.mjs`; those come from the lock file, which `npm audit` checks. GitHub Actions are pinned by commit. Dependabot proposes updates to npm packages, Actions and base images monthly; security fixes come as soon as GitHub reports them.
- Releases publish the npm package through npm trusted publishing, so no long-lived npm token exists, with a CycloneDX SBOM attached to the GitHub release; and the image for amd64 and arm64 with an SBOM and a provenance attestation. The npm package has no npm provenance statement: npm gives those only to packages built from a public source repository.

## 8. Known limitations

- **Not yet tested with a real identity provider** (Microsoft Entra ID, Keycloak); only with a stand-in. Mapping provider claims to roles may differ per provider.
- **Administrator by email address.** An email address in `SPARTA_ADMINS` counts unless the provider marks it unverified (`email_verified: false`). Microsoft Entra ID does not send that claim at all, so the check could not be stricter without locking Entra administrators out. Where people can change their own email address at the provider, list administrators by subject id instead.
- **Rate limits are per instance** and kept in memory. Behind several instances, each counts on its own.
- **No per-project storage quota**, and no idle timeout for sessions (they end 12 hours after sign-in). There is no way yet to end another person's sessions.
- **The audit log has no retention and no export** other than its API.
- **Redaction happens only in the reporter.** The service does not redact what it receives.
- **A young product.** Version 0.x: tested on its own test suite and in a Docker Compose deployment, not yet in many deployments of other teams.
