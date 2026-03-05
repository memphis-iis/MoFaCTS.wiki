# Dependency Policy

**Status:** Reference
**Last Reviewed:** 2026-02-15
**Source:** `svelte-app/docs/DEPENDENCY_POLICY.md`

## Scope

This policy covers dependency updates for:

- `mofacts/package.json`
- `.github` workflows/actions dependencies
- `Dockerfile` and related base/runtime images

## Update Mechanism

- Dependabot is the default automation mechanism (`.github/dependabot.yml`).
- Weekly update PRs are enabled for npm, GitHub Actions, and Docker ecosystems.

## Pinning and Lockfiles

- Application dependencies are locked via `mofacts/package-lock.json`.
- Contributor and CI installs should use `npm ci` (not `npm install`) for reproducible builds.
- Docker images should use explicit version tags (for example `node:22-alpine`, `geoffreybooth/meteor-base:3.4`) rather than floating `latest`.

## `overrides` Policy

The `overrides` block in `mofacts/package.json` is used only for targeted cases:

- Security patching (CVE mitigation).
- Emergency compatibility pinning while upstream fixes are pending.

When adding or changing an override:

1. Link the advisory/CVE or upstream issue in the PR.
2. Explain expected impact and rollback path in the PR description.
3. Remove the override once upstream dependency chains are fixed.

## Review Expectations

- Keep dependency-update PRs focused.
- Run `npm run lint` and `npm run test:ci` before merge (or document why not possible).
- Prefer patch/minor updates first; evaluate major updates separately.



