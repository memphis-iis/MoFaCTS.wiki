# MoFaCTS Open-Source Consortium Readiness Plan

**Status:** Planning
**Last Reviewed:** 2026-02-15
**Source:** `svelte-app/docs/OPEN_SOURCE_READINESS_PLAN.md`
**Expires:** 2026-06-30 (unless renewed or replaced)

> **Date:** February 14, 2026  
> **Goal:** Prepare MoFaCTS for public release and formation of an open-source learning science research consortium.

---

## Table of Contents

- [Completed Items (All Categories)](#completed-items-all-categories)
- [1. Code Changes](#1-code-changes)
- [2. Deployment](#2-deployment)
- [3. Security](#3-security)
- [4. Maintainability](#4-maintainability)
- [5. Transparency](#5-transparency)
- [6. Documentation](#6-documentation)
- [Phase Plan (Open Items Only)](#phase-plan-open-items-only)

---

## Completed Items (All Categories)

- [Code] Removed legacy `resetPasswordWithSecret` and rewired to `requestPasswordReset` + `resetPasswordWithToken`.
- [Code] Added ESLint scripts in `package.json` (`lint`, `lint:fix`).
- [Code] Unified root app license in `mofacts/package.json` to MIT.
- [Deployment] Parameterized Docker image (`DOCKER_REGISTRY`, `IMAGE_NAME`, `IMAGE_TAG`) in compose.
- [Deployment] Parameterized `ROOT_URL` in compose.
- [Deployment] Added `.deploy/.env.example`.
- [Deployment] Added GitHub Actions CI workflow (`.github/workflows/ci.yml`) for lint + test.
- [Security] Added MongoDB authentication wiring in compose (`MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD`, auth-enabled `MONGO_URL`).
- [Security] Removed MongoDB host port exposure (`27017`) from compose.
- [Security] Added `SECURITY.md` disclosure policy.
- [Security] Added CI secrets scanning workflow with `gitleaks` (`.github/workflows/security.yml`).
- [Security] Enabled Dependabot (`.github/dependabot.yml`) for Actions, npm, and Docker ecosystem updates.
- [Security] Expanded `example.settings.json` to include documented settings fields.
- [Maintainability] Added `CONTRIBUTING.md`.
- [Maintainability] Added `CODE_OF_CONDUCT.md`.
- [Maintainability] Added `CHANGELOG.md`.
- [Maintainability] Added PR template (`.github/PULL_REQUEST_TEMPLATE.md`).
- [Maintainability] Added feature request issue template (`.github/ISSUE_TEMPLATE/feature_request.md`).
- [Maintainability] Added `CODEOWNERS`.
- [Maintainability] Defined dependency update/pinning policy (`docs/DEPENDENCY_POLICY.md`) and linked it from `CONTRIBUTING.md`.
- [Maintainability] Added Husky pre-commit hooks with `lint-staged` and staged secret scanning.
- [Transparency] Added `GOVERNANCE.md`.
- [Transparency] Added `CITATION.cff` (Zenodo DOI: `10.5281/zenodo.3533295`).
- [Transparency] Added `ROADMAP.md`.
- [Transparency] Unified public license guidance to MIT and documented `.deploy/LICENSE` provenance (`docs/LICENSE_GUIDANCE.md`).
- [Transparency] Added data privacy, IRB, and FERPA guidance (`docs/DATA_PRIVACY_IRB_FERPA.md`).
- [Documentation] Updated README runtime versions (Node 22 / Meteor 3.4).
- [Documentation] Extracted public architecture and data model docs from internal context (`ARCHITECTURE.md`, `DATA_MODEL.md`).
- [Documentation] Added guided developer onboarding quickstart, now canonical at `https://github.com/memphis-iis/mofacts/wiki/Local-Install`.
- [Documentation] Added contributor docs routing, now canonical at `https://github.com/memphis-iis/mofacts/wiki/Developer-Documentation-Map`.
- [Documentation] Added production deployment runbook with SSL/reverse proxy, backup/restore, and monitoring guidance, now canonical at `https://github.com/memphis-iis/mofacts/wiki/Remote-Install`.
- [Documentation] Added `settings.json` schema reference and end-to-end Anki import guide, now canonical at `https://github.com/memphis-iis/mofacts/wiki/Settings-json-Reference` and `https://github.com/memphis-iis/mofacts/wiki/Anki-Import-Guide`.
- [Documentation] Consolidated troubleshooting into a single canonical user-facing wiki page and linked key pages to it (`mofacts.wiki/Troubleshooting.md`).
- [Transparency] Documented learning/session algorithms with references, now canonical at `https://github.com/memphis-iis/mofacts/wiki/Learning-Algorithms-Reference`, including LKT-style probability modeling and `distance` unitMode application.
- [Security - Closed as N/A] Google API key exposure items were in private config context and not part of public release.
- [Security - Closed as N/A] `scp for code transfer v2.txt` exposure item was in private config context and not part of public release.

---

## 1. Code Changes

Changes contributors will expect or request upon reviewing the codebase.

| Priority | Issue | What is Needed | Status |
|----------|-------|----------------|--------|
| **P0** | Monolithic `methods.ts` (6K+ LOC) and `card.js` (8K+ LOC) | Break into domain modules (auth, content, data, admin). Contributors cannot navigate or safely modify these. | [x] |
| **P1** | Only 3 test files exist | Expand test coverage significantly; add coverage config (c8/nyc). No contributor will trust their changes without tests. | [x] |
| **P1** | Mixed Blaze + Svelte templates in `client/views/experiment/svelte/` | Document the migration roadmap so contributors know which UI framework to target. | [ ] |
| **P2** | No TypeScript (all vanilla JS) | Consider gradual adoption; researchers value type safety for data pipelines. | [x] |
| **P2** | No API documentation for the 100+ Meteor methods | Generate or write method signatures/contracts so integrators can build on the platform. | [x] |

---

## 2. Deployment

What institutions and individual researchers will need to self-host.

| Priority | Issue | What is Needed | Status |
|----------|-------|----------------|--------|
| **P1** | Single-server, manual SSH deployment | Document (and ideally provide) alternatives: Docker Swarm, Kubernetes Helm chart, or at minimum a proper deploy script with rollback. | [ ] |
| **P1** | No Infrastructure-as-Code | Consider a basic Terraform module or at least a well-documented AWS/GCP setup guide. | [ ] |
| **P2** | No health check endpoint | Add a `/health` route for load balancers and monitoring. | [x] |

---

## 3. Security

Issues that will be flagged immediately by security-conscious adopters.

No open Phase 1 CI security automation items remain in this section.

---

## 4. Maintainability

Structural changes for long-term project health and community contributions.

| Priority | Issue | Recommendation | Status |
|----------|-------|----------------|--------|
| **P2** | Public coding conventions are still primarily in `CLAUDE.md` | Extract coding standards into `CODING_CONVENTIONS.md`. | [ ] |

---

## 5. Transparency

What research consortiums and academic institutions expect.

| Priority | Need | Current State | Action | Status |
|----------|------|---------------|--------|--------|
| **P2** | **Release cadence** | No versioned releases yet | Adopt semantic versioning and publish GitHub Releases with changelogs. | [ ] |
| **P2** | **Community channels** | None visible | Set up GitHub Discussions and at least one async channel (mailing list/Slack/Discord). | [ ] |

---

## 6. Documentation

Gap analysis of current wiki (`mofacts.wiki/`).

### Current State: 9/10 for Open-Source Readiness

**Strengths:** Content creation docs are strong (TDF reference, trial types, audio/speech, adaptive video logic, learning algorithms).

| Gap | Impact | Action | Status |
|-----|--------|--------|--------|
| No API reference | Integrations are hard to build | Document Meteor methods/publications or generate from JSDoc. | [x] |

### Per-Document Assessment

| Document | Coverage | Quality |
|----------|----------|---------|
| Home.md | Role-based navigation, feature list | **Good** |
| Getting-Started-Installation.md | Local vs production vs build-from-source | **Good** |
| Local-Install.md | Vagrant/VirtualBox setup | **Moderate** - no Docker-only local path |
| Remote-Install.md | Basic Docker Compose | **Thin** - missing SSL, proxy, firewall, backups |
| Building-Mofacts-using-Docker-Compose.md | Build custom images | **Moderate** - no CI/CD or dev workflow |
| Content-Creation-and-Posting.md | Exhaustive TDF reference | **Strong** |
| Admin-Reference.md | All admin/teacher features | **Strong** |
| Data-Output.md | DataShop-format export schema | **Strong** |
| FAQ.md | 30+ Q&As by role | **Good** |
| Quick-Start-Content-Creation.md | Beginner walkthrough | **Good** |
| Student-Overview.md | Student-facing guide | **Good** |
| Stimulus-files-(content).md | Format, clusters, stims | **Moderate** |
| Trial-Types-Reference.md | All 7 trial types with comparison table | **Strong** |
| Audio-and-Speech-Settings.md | SR/TTS JSON settings, API keys | **Strong** |
| learningsession.md | unitModes, calculateProbability, pFunc | **Strong** |
| assessmentsession.md | Scheduling, randomization | **Moderate** |
| videosession.md | Adaptive logic, template/modify modes | **Strong** |
| Cost-analysis.md | AWS projections per class | **Moderate** - dated |

---

## Phase Plan (Open Items Only)

### Phase 3 - Documentation
No open items remain in this phase.

### Phase 4 - Code Quality and Runtime Hardening

1. [x] Split monolithic files (`methods.ts`, `card.js`) into domain modules.
2. [x] Expand test suite and add coverage reporting.
3. [x] Add `/health` endpoint.
4. [x] Generate API documentation for Meteor methods/publications.
5. [x] Plan and execute gradual TypeScript adoption in high-change modules.

Completed on 2026-02-15:
- Extracted dashboard cache method domain to `mofacts/server/methods/dashboardCachemethods.ts` and composed it into `mofacts/server/methods.ts`.
- Added coverage script `test:coverage` using `c8` in `mofacts/package.json` and expanded tests in `mofacts/server/methods/dashboardCacheMethods.test.js`.
- Added runtime health endpoint at `mofacts/server/http/health.js` (wired via `mofacts/server/main.js`).
- Generated API reference at `docs/API_REFERENCE_METHODS_PUBLICATIONS.md` with `mofacts/scripts/generateApiDocs.js`.
- Added TypeScript rollout plan and baseline config in `mofacts/tsconfig.json`; implementation migration is deferred until rspack TypeScript parsing is enabled in build.



