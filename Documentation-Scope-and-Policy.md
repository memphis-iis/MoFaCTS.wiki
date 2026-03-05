# Documentation Scope and Policy

**Last Updated:** 2026-03-04 | **Scope:** `svelte-app` only | **Audience:** All roles

This page defines where MoFaCTS documentation lives and what it covers.

## Scope: What Is Documented

- **Canonical product documentation covers the current MoFaCTS deployment under `svelte-app/` only.**
- The `legacy-app/` codebase is **archived**. It is **not actively documented** and should not receive new docs beyond a brief "archived" notice and a pointer to the current system.

## Source of Truth Rules

- **Wiki is canonical** for stable documentation: onboarding, operations, authoring, architecture, data model, algorithms, FAQs, troubleshooting.
- **Repository docs (`svelte-app/docs/`, `svelte-app/mofacts/docs/`) are non-canonical** and should be used only for:
  - temporary planning notes,
  - implementation reference (developer-only),
  - migration work-in-progress.
- Imported wiki pages copied from repo docs must preserve an explicit `Source:` line to maintain provenance.

If guidance conflicts, follow the wiki first, then verify against code.

## Writing Guidelines (To Prevent Drift)

- Prefer **links** to canonical wiki pages instead of duplicating procedures in repo READMEs.
- Any repo doc that remains should clearly state:
  - `Status: Planning` or `Status: Reference`,
  - the owning area (e.g., card UI, SR/TTS, deployment),
  - the wiki page that will eventually supersede it (if applicable).
- Avoid embedding secrets or secret-like strings in any docs.

## Entry Points

- Role navigation: `Home`
- Contributor routing: `Developer-Documentation-Map`

