# Wiki Reorganization and Modernization Plan

**Created:** 2026-02-15  
**Scope:** `mofacts.wiki` user-facing documentation

## Goal

Modernize and simplify the wiki so it matches the current MoFaCTS deployment and contributor workflow, while reducing duplicated troubleshooting and stale setup guidance.

## Audit Summary (Condensed)

1. Deployment docs still reference legacy `mofacts-docker`/Vagrant flow in multiple pages.
2. `settings.json` examples in wiki do not match current app configuration shape.
3. Troubleshooting content is duplicated across installation/content/audio/FAQ docs.
4. FAQ is overloaded with operational troubleshooting instead of concise Q&A.
5. Page metadata and structure are inconsistent across pages.

## Execution Order

### Phase A - Troubleshooting Consolidation

1. Create canonical troubleshooting page (`Troubleshooting.md`).  
   Status: Completed (created).
2. Replace duplicate troubleshooting sections in:
   - `Getting-Started-Installation.md`
   - `Quick-Start-Content-Creation.md`
   - `Audio-and-Speech-Settings.md`
   - `FAQ.md` (Technical Issues section)
3. Add clear links to `Troubleshooting.md` from Home and Sidebar.

### Phase B - Installation/Deployment Modernization

1. Rewrite installation docs to match current repository/deploy workflow:
   - `Getting-Started-Installation.md`
   - `Local-Install.md`
   - `Remote-Install.md`
   - `Building-Mofacts-using-Docker-Compose.md`
2. Replace legacy references to `mofacts-docker` and Vagrant-first paths.
3. Align guidance with current Docker Compose + `.env` + mounted settings flow.
4. Add cross-links to canonical deployment runbook/troubleshooting resources.

### Phase C - FAQ Refactor

1. Keep FAQ focused on conceptual/common product questions.
2. Move operational debugging details to `Troubleshooting.md`.
3. Replace long technical blocks with short answers + links.

### Phase D - Consistency Pass

1. Ensure every major page has:
   - H1 title
   - Last Updated
   - audience/context line
   - See Also block
2. Normalize command style (`docker compose` preferred, avoid mixed legacy command forms unless explicitly needed).

## Deliverables

1. Updated wiki navigation that points to canonical troubleshooting.
2. Modernized install/deploy/build docs.
3. Leaner FAQ with clear escalation path.
4. Reduced duplication and improved maintainability.

## Definition of Done

1. No duplicate troubleshooting sections remain in target pages.
2. Install/deploy docs no longer rely on legacy `mofacts-docker` assumptions.
3. FAQ technical issue section replaced with reference to `Troubleshooting.md`.
4. Home and Sidebar include Troubleshooting in primary navigation.

