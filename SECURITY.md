# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| Latest minor (`1.x`) | Yes |
| Older minors | No — please upgrade |

## Reporting a vulnerability

**Do not open a public GitHub Issue for security vulnerabilities.**

Please report them privately via [GitHub's private vulnerability reporting](https://github.com/nanokajs/nanoka/security/advisories/new).

Include:
- A description of the vulnerability and its impact
- Steps to reproduce or a minimal proof of concept
- The adapter involved (D1 / Turso / both), if relevant
- The version of `@nanokajs/core` affected

We aim to acknowledge reports within **3 business days** and to publish a fix or advisory within **14 days** for confirmed issues.

## Scope

Nanoka is a server-side framework. In-scope concerns include:

- Input validation bypass (Zod / Hono validator)
- SQL injection via Drizzle adapter or batch API
- Unintended exposure of DB-only fields (e.g. `passwordHash`) in generated validators or OpenAPI output
- Dependency vulnerabilities in `@nanokajs/core` or `create-nanoka-app`

Out-of-scope (handled upstream):

- Vulnerabilities in Hono, Drizzle, Zod, or Cloudflare Workers runtime
- Issues in user-written application code
