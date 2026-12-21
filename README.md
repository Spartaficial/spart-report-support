# SPART-Report — Support

Questions, bug reports and feature requests for **SPART-Report**, Spartaficial's Playwright test reporter, live here, together with its documentation and the files to host its service.
The source code is not public; this repository is where you reach the people who write it.

**[Open an issue →](https://github.com/Spartaficial/spart-report-support/issues/new/choose)**

## What it is

| Part | What it is |
| --- | --- |
| [`@spartaficial/spart-report`](https://www.npmjs.com/package/@spartaficial/spart-report) | The Playwright reporter and the `spart-report` command. It writes a report that opens from disk, leads with failures grouped by cause, compacts polling steps, and keeps the history of earlier runs |
| `ghcr.io/spartaficial/spart-report-server` | The optional service, a container image: keeps the results of many runs in one place, serves their reports from a web address, and gives coding agents read-only MCP tools |

## Getting started

```sh
npm install --save-dev @spartaficial/spart-report
```

```ts
// playwright.config.ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
	reporter: [["list"], ["@spartaficial/spart-report", { report: true }]],
});
```

Run your tests as usual. The results land in `sparta-results/` and the report in `sparta-report/index.html`; open it straight from disk. Nothing in your tests changes.

For a report that knows the runs before it (new failures, "failing 4 runs", trends), write `{ history: true }` in place of `{ report: true }`, and keep the folder `.sparta-store` between runs.

Requirements: Node.js `^22.18.0 || >=24.11.0` and Playwright 1.63 or newer. The package is ES modules only; it works from CommonJS projects on those Node versions.

## Documentation

| Guide | Contents |
| --- | --- |
| [Usage](docs/usage.md) | Reporter options, the command line, normalisation rules, history, known issues, coding agents |
| [CI recipes](docs/ci.md) | GitHub Actions, Azure DevOps, GitLab CI and Jenkins |
| [Hosting the service](docs/service.md) | The container image with Postgres, TLS, sign-in, agents over MCP, settings, backups |
| [Security overview](docs/security.md) | For the IT or security team that decides whether the service may run |
| [Analytics](docs/analytics.md) | What every figure in the report means and how it is computed |

## Host the service

The service is optional: without it, the reporter still writes a report and a history on disk. To host it, take the [`deploy`](deploy) folder of this repository: a Docker Compose file with Postgres, an extra file that puts Caddy with TLS in front of it, and an example `.env`. [Hosting the service](docs/service.md) walks through it.

## Asking for help

- **Something broke or behaves wrongly:** open a [bug report](https://github.com/Spartaficial/spart-report-support/issues/new?template=bug_report.yml). The version, the reporter options you use and, where you can share it, the report or the `sparta-results` folder are the fastest route to a fix.
- **Something is missing:** open a [feature request](https://github.com/Spartaficial/spart-report-support/issues/new?template=feature_request.yml).
- **Not sure how something works:** ask a [question](https://github.com/Spartaficial/spart-report-support/issues/new?template=question.yml).
- **Something you would rather not ask in public:** email [spartaficial@cerios.com](mailto:spartaficial@cerios.com). Issues here are public.
- **A security problem:** see [SECURITY.md](SECURITY.md). Please do not open a public issue.

> Never paste a service token (`SPARTA_TOKEN`) or a database password into an issue. Reports, screenshots and traces show your application and your test data: share only what may be public.

## Licence

SPART-Report is licensed under the Apache License 2.0 and needs no licence key. Tests you write and the results and reports they produce are yours.

