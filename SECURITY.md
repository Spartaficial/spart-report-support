# Security

Please report a security problem in SPART-Report privately, not as a public issue.

- **Preferred:** use [Report a vulnerability](https://github.com/Spartaficial/spart-report-support/security/advisories/new) on this repository. Only the maintainers can see it.
- **Or email** [spartaficial@cerios.com](mailto:spartaficial@cerios.com) with "Security" in the subject.

Include what is affected (the npm package `@spartaficial/spart-report` or the service image `ghcr.io/spartaficial/spart-report-server`), its version, what an attacker could do, and the steps or input that show it. We reply within five working days and keep you informed until it is fixed. When a fix is released, the advisory names you unless you prefer otherwise.

## In scope

- The reporter and the `spart-report` command (npm package).
- The service (container image): its HTTP API, sign-in, roles and tokens, uploads, the report pages and the MCP endpoint.
- The example deployment in [`deploy`](deploy).

How the service is built to be secure, and what it does not do, is described in the [security overview](docs/security.md).

## Supported versions

Until version 1.0, only the newest release of the npm package and of the service image gets security fixes. Upgrade to it to receive them.
