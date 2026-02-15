# Developer Documentation Map

**Last Updated:** 2026-02-15 | **For:** Contributors to `svelte-app`

Use this page as the canonical map for development docs.

## Documentation Split Policy

- Wiki pages are canonical for stable onboarding, architecture, data model, deployment, and settings guidance.
- `svelte-app/docs` is for current reference material, design notes, and planning docs that may change quickly.
- If guidance conflicts, follow this wiki first, then verify against code.
- Scope: This documentation map covers **`svelte-app/` only**. `legacy-app/` is archived and not actively documented.

## Start Here (In Order)

1. [Local Install](Local-Install)
2. https://github.com/memphis-iis/mofacts/blob/main/svelte-app/CONTRIBUTING.md
3. [Developer Architecture](Developer-Architecture)
4. [Developer Data Model](Developer-Data-Model)

## Task-to-Doc Routing

- Production deployment operations: [Remote Install](Remote-Install)
- Runtime configuration details: [Settings.json Reference](Settings-json-Reference)
- Learning/session selection logic: [Learning Algorithms Reference](Learning-Algorithms-Reference)
- Meteor method contract format: [Developer API Method Contracts](Developer-API-Method-Contracts)
- Instructor/content workflow for Anki imports: [Anki Import Guide](Anki-Import-Guide)
- Security disclosure and reporting: https://github.com/memphis-iis/mofacts/blob/main/svelte-app/SECURITY.md

## Current Reference Docs Kept in Repository

These remain in `svelte-app/docs` as implementation-time reference (not canonical wiki content):

- `DATA_PRIVACY_IRB_FERPA.md`
- `DEPENDENCY_POLICY.md`
- `LICENSE_GUIDANCE.md`
- `CARD_JS_ARCHITECTURE.md`
- `SR_SM_SYNCHRONIZATION_DESIGN.md`
- `STATE_MACHINE_TRACING_GUIDE.md`
- `OPEN_SOURCE_READINESS_PLAN.md`
- `CARD_STATE_CONTAINMENT_PLAN.md`
- `UISETTINGS_OLD_VS_NEW_COMPARISON.md`

## UI Contribution Targeting

- New UI work should default to Svelte paths under `mofacts/client/views/experiment/svelte/`.
- Blaze code remains in production flows; touch Blaze only when task scope requires it.
- When changing legacy flows, document migration intent toward Svelte.

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Troubleshooting](Troubleshooting)
- [Settings.json Reference](Settings-json-Reference)
- [Developer API Method Contracts](Developer-API-Method-Contracts)
- [Glossary](Glossary)
- [Documentation Scope and Policy](Documentation-Scope-and-Policy)
