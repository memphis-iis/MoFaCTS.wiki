# TypeScript Adoption Plan

**Source:** `svelte-app/docs/TYPESCRIPT_ADOPTION_PLAN.md`

Date: 2026-02-15
Scope: `svelte-app/mofacts`

## Goals

- Improve change safety in high-churn runtime modules.
- Add types without requiring a full repo rewrite.
- Keep JS interoperability during migration.

## Current Execution

- Added baseline compiler config in `mofacts/tsconfig.json`.
- Hotfix note (2026-02-15):
  - Initial `deliveryParamsStore.ts` trial was reverted after production build failure in rspack (`swc-loader` parsed TS as JS).
  - Runtime remains on `mofacts/client/lib/state/deliveryParamsStore.js` until TS parsing support is enabled in build pipeline.

## Incremental Rollout

1. Migrate high-change state modules:
- `client/lib/state/uiSettingsStore.js`
- `client/lib/state/audioState.js`
- `client/views/experiment/modules/cardStore.js`

2. Add TS-first utility typing for Svelte card services:
- `client/views/experiment/svelte/services/*.js`
- `client/views/experiment/svelte/machine/*.js`

3. Add typed server method contracts:
- Define request/response interfaces for method groups in `server/methods/*`.
- Keep runtime validation (`check`, role checks) as the source of truth.

4. Tighten compiler settings in phases:
- Phase A: `strict: true` on TS files only (current).
- Phase B: enable `checkJs` for selected folders.
- Phase C: enforce no-implicit-any in migrated modules.

## Guardrails

- Preserve existing public method names and payload shapes.
- Keep `.js` compatibility exports during transition.
- Require a migration test for each newly typed module.


