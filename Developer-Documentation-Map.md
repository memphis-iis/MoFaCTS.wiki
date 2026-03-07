# Developer Documentation Map

**Last Updated:** 2026-03-07 | **For:** Contributors to `svelte-app`

Use this page as the canonical map for development docs.

## Documentation Split Policy

- Wiki pages are canonical for stable onboarding, architecture, data model, deployment, and settings guidance.
- `svelte-app/docs` is for current reference material, design notes, and planning docs that may change quickly.
- Imported snapshots from `svelte-app/docs` are maintained in wiki pages with explicit `Source` lines.
- If guidance conflicts, follow this wiki first, then verify against code.
- Scope: This documentation map covers **`svelte-app/` only**.

## Start Here (In Order)

1. [Local Install](Local-Install)
2. https://github.com/memphis-iis/mofacts/blob/main/svelte-app/CONTRIBUTING.md
3. [Developer Architecture](Developer-Architecture)
4. [Developer Data Model](Developer-Data-Model)

## Task-to-Doc Routing

- Production deployment operations: [Remote Install](Remote-Install)
- Runtime configuration details: [Settings.json Reference](Settings-json-Reference)
- Operations/security workflow touchpoints: [Admin Reference](Admin-Reference)
- Learning/session selection logic: [Learning Algorithms Reference](Learning-Algorithms-Reference)
- Public crawlability and AI discoverability plan/integration: [SEO and AI Discoverability](SEO-and-AI-Discoverability)
- Meteor method contract format: [Developer API Method Contracts](Developer-API-Method-Contracts)
- Instructor/content workflow for Anki imports: [Anki Import Guide](Anki-Import-Guide)
- Security disclosure and reporting: https://github.com/memphis-iis/mofacts/blob/main/svelte-app/SECURITY.md

## Integrated Reference and Planning Pages

These pages were integrated from `svelte-app/docs` and include source attribution:

- [svelte-app/docs Integration Index](Svelte-App-Docs-Reference-Index)
- [Data Privacy, IRB, and FERPA Notes](Data-Privacy-IRB-FERPA-Notes)
- [Dependency Policy](Dependency-Policy)
- [License Guidance](License-Guidance)
- [Card.js Architecture Reference](Card-js-Architecture-Reference)
- [Card State Containment Plan](Card-State-Containment-Plan)
- [SR/SM Synchronization Design](SR-SM-Synchronization-Design)
- [State Machine Tracing Guide](State-Machine-Tracing-Guide)
- [Open Source Consortium Readiness Plan](Open-Source-Consortium-Readiness-Plan)
- [TypeScript Adoption Plan](TypeScript-Adoption-Plan)
- [Developer API Methods and Publications Reference](Developer-API-Methods-and-Publications-Reference)
- [Documentation Audit Report (2026-02-15)](Documentation-Audit-Report-2026-02-15)

## UI Contribution Targeting

- New UI work should default to Svelte paths under `mofacts/client/views/experiment/svelte/`.
- Blaze code remains in production flows; touch Blaze only when task scope requires it.
- When changing Blaze-connected flows, keep behavior aligned with the active Svelte-target architecture.

## See Also

- [Developer API Method Contracts](Developer-API-Method-Contracts)
- [Documentation Scope and Policy](Documentation-Scope-and-Policy)
- [Glossary](Glossary)
- [Troubleshooting](Troubleshooting)

