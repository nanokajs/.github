<p align="center">
  <img src="./nanoka-logo.png" alt="Nanoka" width="160" />
</p>

# nanokajs

**Nanoka** is a thin, opinionated framework for building REST APIs on Cloudflare Workers + D1.

A single model definition is the source of truth for your DB schema, TypeScript types, and base validation — while keeping DB shape and API shape deliberately separate.

> **80% automatic, 20% explicit.**  
> When you need to diverge — say, omitting `passwordHash` from responses — it's one clear line in your route handler, not a hidden framework option.

## Stack

| Layer | Technology |
|---|---|
| Runtime | Cloudflare Workers |
| Database | D1 (SQLite) · Turso / libSQL |
| Router | Hono |
| ORM | Drizzle ORM |
| Validation | Zod |
| OpenAPI | Auto-generated from model definitions |

## Packages

| Package | Description |
|---|---|
| [`@nanokajs/core`](https://github.com/nanokajs/nanoka) | Core framework |
| [`create-nanoka-app`](https://github.com/nanokajs/nanoka/tree/main/packages/create-nanoka-app) | Scaffold CLI |

## Quick start

```bash
npm create nanoka-app@latest my-api
cd my-api
npm install
```

## Links

- [Documentation](https://github.com/nanokajs/nanoka#readme)
- [Changelog](https://github.com/nanokajs/nanoka/releases)
- [npm: @nanokajs/core](https://www.npmjs.com/package/@nanokajs/core)
