# Contributing to nanokajs

Thank you for your interest in contributing! This document covers the workflow for the [`nanoka`](https://github.com/nanokajs/nanoka) repository. If you are filing an issue or opening a PR in a different repo in this org, the same principles apply.

## Before you start

- Check open [Issues](https://github.com/nanokajs/nanoka/issues) and [PRs](https://github.com/nanokajs/nanoka/pulls) to avoid duplicating effort.
- For large changes or new API surface, open an Issue first so we can align on design before you invest implementation time.
- Nanoka has deliberate scope limits (no custom migration engine, no complex query DSL, no auth). If you are unsure whether a feature fits, ask in the Issue.

## Setup

```bash
git clone https://github.com/nanokajs/nanoka.git
cd nanoka
pnpm install
pnpm build
```

Requires Node.js 20+ and pnpm 9+.

## Development workflow

```bash
pnpm -C packages/nanoka test        # run all library tests
pnpm -C packages/nanoka typecheck   # tsc --noEmit
pnpm lint                           # Biome lint across the repo
pnpm format                         # Biome format-write
```

All checks must pass before a PR can be merged.

## Pull request guidelines

- **Scope**: one logical change per PR. Bug fix or new feature — not both.
- **Tests**: add or update tests when behaviour or public types change.
- **Versioning**: any change to `packages/nanoka` or `packages/create-nanoka-app` requires a version bump in the same PR.
  - Bug fix / docs / test → patch (`n.n.x`)
  - New API / new feature → minor (`n.x.0`)
  - Breaking change to a stable API → major (`x.0.0`) — confirm with maintainers first
- **Adapter coverage**: if your change touches the query path, verify it works for both the D1 adapter and the Turso/libSQL adapter.
- **No new dependencies** without discussion. Each dependency is a supply-chain surface.

## Commit style

Use a short imperative subject line (`fix:`, `feat:`, `docs:`, `chore:`). No strict Conventional Commits enforcement, but keep it readable.

## Reporting security issues

Do not open a public Issue for security vulnerabilities. See [SECURITY.md](SECURITY.md).

## Code of conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). Be kind.
