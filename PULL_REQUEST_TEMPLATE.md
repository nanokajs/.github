## Summary

<!-- What does this PR change and why? -->

## Type of change

- [ ] Bug fix (patch bump)
- [ ] New feature / API (minor bump)
- [ ] Breaking change (major bump — confirm with maintainers first)
- [ ] Docs / tests / tooling only (patch bump)

## Checklist

- [ ] Tests added or updated
- [ ] `pnpm -C packages/nanoka typecheck` passes
- [ ] `pnpm lint` passes
- [ ] Version bumped in `packages/nanoka/package.json` (and `packages/create-nanoka-app/package.json` if affected)
- [ ] `docs/implementation-status.md` updated if shipped API surface changed
- [ ] Tested against D1 adapter (if query path changed)
- [ ] Tested against Turso/libSQL adapter (if query path changed)
