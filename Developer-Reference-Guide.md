# Developer Reference Guide

Use this guide to locate implementation owners and understand how the application, learning components and saved learner state work together. Setup and deployment procedures are linked below.

On this page: [codebase](#codebase-map) · [launch and runtime](#runtime-architecture) · [SPARC execution](#sparc-execution-and-persistence) · [runtime files](#main-runtime-files) · [data model](#data-model) · [API](#api-surface) · [card lifecycle](#card-runtime-and-state-machine) · [state ownership](#card-state-ownership) · [AI authoring pipeline](#ai-content-creator-pipeline) · [development verification](#reproducible-development-and-verification).

## Start Here

- Set up the development server and run the repository’s checks. [Local Install](Local-Install)
- Find the code responsible for a feature. [Codebase map](#codebase-map)
- Trace a documented lesson setting to its implementation. [TDF field reference](Content-Creation-Reference-Tables) · [Settings and configuration](#source-of-truth)
- Deploy and verify a running site. [Deployment Guide](Deployment-Guide) · [Remote Install](Remote-Install) · [Runtime settings](Settings-json-Reference)
- Operate a site. [Site Administration](Admin-Reference) · [Security Audit Operations](Security-Audit-Operations) · [Custom Help Page Setup](Custom-Help-Page-Setup)
- Review licensing and plan infrastructure costs. [License guidance](License-Guidance) · [Implementation cost examples](MoFaCTS-Implementation-Cost-analysis)
- Diagnose operational failures. [Troubleshooting](Troubleshooting#administrator-and-developer-diagnostics)

## Source of Truth

- The wiki is canonical for stable contributor guidance.
- The code is canonical for exact runtime behavior.
- Public release-facing docs live in the repository root `docs/` folder; longer operational/user guidance lives in this wiki.

### Central theme authority

The selected application theme controls learner presentation, including authored and LLM-generated instructional markup. [Learner theme preference](Profile-and-Account-Menu#visual-preferences) Content supplies semantic headings, emphasis, lists, tables, figures, and choices underneath that theme. SPARC owns instruction and rendering semantics; it does not own an independent visual design.

Shared application rules live in `mofacts/public/styles/classic.css`; instructional presentation lives in the centrally loaded `mofacts/public/styles/instructional-content.css`. Reuse existing application properties for spacing, colors, typography, borders, rounding, shadows, focus, feedback, and motion. Semantic tables share one application rule whether or not they have Bootstrap's `.table` class. Figure rounding and table cell padding must track the theme. Do not restore local learner-renderer styles or add a parallel SPARC token system.

See the repository's `docs/theme-presentation.md` for the exact ownership and focused checks. Review Default and Dark Industrial at desktop and narrow widths, then restore the original personal theme. Presentation review must preserve instructional behavior, content, and durable learner records.

The instructional content library also uses the learner's `SparcNode` renderer and shared `SparcFigure` presentation. Its thumbnails clip the complete rendering; they do not truncate Markdown or apply a separate font/table style. Library wrappers retain inspection, revision, reuse, lazy loading, and full-size image access. Inspection choices are read-only and cannot write learner history; answer metadata remains outside the learner preview.

## Codebase Map

MoFaCTS owns its Meteor shell and persistence under `mofacts/`. Executable pedagogical behavior lives under root `learning-components/` and receives explicit runtime dependencies from the application.

```text
MoFaCTS/
  mofacts/              Meteor app shell, UI, server, common collections, custom Meteor packages
  learning-components/  unit engines, adaptive model code, content interpretation, runtime contracts
  examples/             typed contributor examples
  deploy/               canonical Docker Compose, hotfix, and deployment workflow
  app/                  app-shell architecture scaffolds
  packages/             public API scaffolds and the executable phet-monitor package
```

## Runtime Architecture

Meteor starts the browser through `mofacts/client/index.ts` and the server through `mofacts/server/main.ts`. `client/lib/router.ts` registers the routes. `server/serverComposition.ts` and `server/publications.ts` wire methods and reactive reads to their authorization and storage owners. The browser combines a Blaze application shell and management tools with a Svelte learner runtime. Meteor DDP and HTTP connect it to the application server, MongoDB and asset storage. The app supplies identity, persistence, transport and presentation services. Learning components own pedagogical calculations and unit behavior.

### Lesson launch preparation

Learner delivery uses `/content/:tdfId`, mounted through `contentRoute.ts`, with instruction entry through `/instructions/:tdfId`. `lessonRoute.ts` and `activeLessonRoute.ts` carry the root lesson, course-assignment launch descriptor and practice mode across navigation and reload. Launch identity distinguishes learner, root TDF, active TDF, unit and attempt. A course-only lesson requires its course descriptor; a direct URL cannot create enrollment or assignment access.

`contentSurfaceInit.ts` coordinates bootstrap. `contentLaunchCoordinator.ts` tracks content resolution, progress restoration, engine initialization, first-trial preparation, first render and activation. Input opens only after activation and runtime readiness. Missing identity or an invalid phase transition produces an explicit failure.

The shared `mofacts/client/lib/lessonLaunchInitializer.ts` prepares content and progress for dashboard and route launchers. It applies `initializeLessonLaunchEntry` before returning, so first-unit instruction identity exists even when a cold route defers navigation. Callers retain audio warmup, learner overrides and loading feedback; they must not duplicate instruction Session initialization.

A fresh launch saves its initial question mapping before entering instructions, using canonical clusters and the authored shuffle/swap settings. Navigation waits for that save, preventing instruction-only advancement from preceding mapping creation. Reloads reuse valid saved mappings. Cold instruction URLs with progress enter the content-resume lifecycle, which restores the saved unit and lesson/course descriptor. History writers must not invent a unit number or weaken history validation. Completed lessons retain their completion restriction; invalid saved attempts require review rather than automatic resetting.

Experiment sign-in uses `isLoggingIn` to keep the form hidden during launch. The theme autorun and queued paint callback cannot reveal it while that state is true or after the computation stops. Failed launches restore the form through `restoreVisibleSignInScreen`. The isolated `scripts/signInVisibility.test.cjs` check covers authentication/paint timing.

Required experiment-state initialization and transition saves must acknowledge a persisted state identity before publishing local state. Rejections enter the terminal runtime error state, disable input and stop audio. The inline error/reload workflow owns recovery; saved continuation and intentionally transient progressive practice retain their own paths. Failure diagnostics omit raw state, event and learner payloads.

### Canonical stimuli and interpreted content

`runtimeStimuli.getStimCluster` checks the saved permutation against the loaded cluster count and rejects missing mappings, invalid shuffled indexes and missing mapped clusters. Engine selection and card construction propagate that failure. An authored empty cluster is valid; a missing cluster cannot be replaced with one.

The app's `runtimeStimuli.ts` shares one interpreted deck snapshot and one permutation validation across engine construction. Reactive source or mapping changes evict both; `clearRuntimeStimulusCache` releases them during launch preparation and full cleanup. Each lookup clones only the selected cluster to preserve mutation isolation. Interpretation and shuffle/swap algorithms belong to `learning-components/content/tdf/`; assessment final ordering uses the same permutation owner.

### Course authorization and snapshots

Individual and progressive launches check the selected assignment, current enrollment, course dates and release time through `enrolledCourseLessons.ts`. Course owners and administrators can preview assignments without joining. Public course discovery gives learners a way to join. Practice lists only independently public, owned and directly shared lessons. A saved condition and the learner's progress survive switching assignments. The current route determines course attribution. Removing a section removes its enrollment references and invalidates assigned/public snapshots that reference the course.

Course creation and editing use `courseMethods.ts` and `courseSectionEdit.ts`. Section edits preserve IDs and validate the complete set in a replica-set transaction. The server-side edit method supports administrator reassignment of the owner, while the current Course Management form submits the existing owner. Course management and reports include all courses for the selected instructor. Learner directories use the course date window. New courses omit the semester field, and existing values are ignored. Course names are checked per instructor on creation, renaming and ownership transfer. [Course workflow](Class-Setup-and-Assignment-Workflow)

Courses requests `getLearnerCoursesSnapshot` once on entry. The server applies newly committed dashboard history, then joins current progress for the displayed lessons and progressive members with cached course metadata. Progress and settings saves leave that metadata intact. Practice, Courses, analytics, sign-in and direct lesson routes all use `lessonLaunchRunner.ts`.

Course snapshot version 6 represents lessons needing identity repair as unavailable. Practice snapshot version 5 excludes course-only lessons and carries repair status. The course snapshot uses a server-owned `expiresAt` deadline for the next course start or end, assignment release or overdue-label change. Hidden future courses contribute their start boundary. Each response supplies a fresh, unpersisted `serverNow`. The browser uses that server-relative interval and a monotonic clock. The cache rebuilds on expiry without requiring practice history, and an open Courses page schedules one deadline refresh plus focus/visibility expiry checks. Old derived caches rebuild lazily. Teacher discovery uses current Roles assignments.

### Application and component responsibilities

Meteor methods own database access, authorization, secrets and external calls that require a server. Publications supply reactive reads, and shared collections are defined in `mofacts/common/Collections.ts`. `meteorIntegration.ts` mounts the Svelte runtime from the Blaze route. `ContentSurface.svelte` composes flashcard, video and SPARC surfaces while their pedagogical algorithms remain in learning components.

The SPARC production rules and instructional controller own dialogue decisions. The OpenRouter adapter in `learning-components/units/sparcsession/sparcDialogueOpenRouterAdapter.ts` realizes assessment and generation requests using explicit transport, embedding, checkpoint, persistence, media and diagnostic dependencies. Its app factory owns Meteor integration and browser caches. Blocks placement, scoring, question gates and replenishment belong to `learning-components/runtime/blocksGameEngine.ts`; app machine/session state and Svelte presentation remain in `mofacts/`.

Learner analytics follows the same division. `server/methods/learnerAnalyticsMethods.ts` supplies authorized, field-limited history pages with a bounded snapshot cursor. `client/views/home/learningAnalytics/learnerAnalyticsCalculation.ts` computes aggregates and model progress in the browser; the server does not maintain a learner-model computation cache. Both paths are under `mofacts/`.

Practice totals may be unknown (`null`). The shared `practiceMetrics.ts` formatter shows the practiced count alone in that case and adds a denominator only for a numeric total. Do not coerce unknown totals to zero or load full stimulus sets solely for that display.

`npm run lint` and `npm run security:surfaces` check that direct registrations use reviewed source owners. When a method, publication, HTTP handler or export changes, update the owner's registration descriptor and corresponding verification catalog. Management route metadata names the registered server surfaces used by that page. Keep the presentation policy and server authorization independently correct. The sealed startup registry records installed surfaces and verification identities. See [Inspect the application surface inventory](Security-Audit-Operations#inspect-the-application-surface-inventory) to verify the running artifact.

### Learning component registration

Production extensions are loaded through `learning-components/defaultLearningComponentCatalog.ts`. The default unit list is in `learning-components/units/defaultUnitComponents.ts`. `createUnitEngine.ts` validates and registers its manifests with the context supplied by `mofacts/client/views/experiment/unitEngine.ts` and `unitEngineRuntimeContext.ts`. The catalog is an explicit list compiled with the application. A lesson package supplies configuration for those components.

`engineConstructors.ts` maps a TDF unit to an engine at launch and resume. The engine names below are internal keys. Authors select a unit using the TDF shape. [Unit fields](Content-Creation-Reference-Tables#unit)

| TDF unit shape | Engine key |
| --- | --- |
| `learningsession` | `model` |
| `assessmentsession` | `schedule` |
| `videosession` | `video` |
| `sparcsession` | `sparc` |
| `gazecalibrationsession` | `gaze-calibration` |
| `skeletondemosession` | `skeleton-demo` |
| Instruction text or picture without a runnable session selector | `instruction-only` |

For a new unit, define the engine and its manifest in `learning-components/units/`, declare the host capabilities and named server methods it needs, and add the manifest to the default unit list when it should ship. Missing capabilities, missing named methods, and conflicting registered keys fail registration. To make the engine selectable in a lesson, wire its authored shape through the TDF field registry and schema, launch and resume resolution, and the learner surface it requires. Gaze calibration and skeleton demo implement a complete display-only lifecycle. Practice engines use the shared practice base. Add verification for the full entry path and changed history behavior. [Learning component contracts](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/learning-component-contracts.md)

Use `learning-components/units/UnitEngine.ts` for the active lifecycle and `examples/minimal-unit-type/MinimalFlashcardUnit.ts` for a typed illustration. That example is outside the runtime catalog. Its load method resets an in-memory cursor and leaves scoring to its caller, so implementing history and resume remains part of a production extension.

A trial display has its own registration boundary. The default catalog supplies the `sparc` display adapter. The app registers it through `registerDefaultTrialDisplayComponents()` and the SPARC controller consumes it. An adapter supplies display and result handling for its display type. It does not make a new TDF unit selectable or replace the engine's scheduling and completion responsibilities.

### History-first resume architecture

Unit engines consume the canonical nested clusters from the active TDF's `rawStimuliFile.setspec.clusters`. Preserve authored cluster and stimulus identities. Do not reconstruct cluster structure by decoding flattened KC numbers or use a displayed filename as the runtime identity. Launch preparation must make the canonical stimulus source available before model initialization.

The current experiment runtime uses a history-first persistence model:

- `Histories` is the canonical committed interaction log for learning, assessment, hidden-item actions, and video checkpoint question progress.
- Learning resume reconstructs model state from history, then recomputes the next best card at resume time instead of restoring a persisted per-card cache.
- Assessment resume derives question position from completed history count plus the persisted schedule artifact.
- Ordinary video question resume combines committed checkpoint history with the current checkpoint schedule. Timed worksheets restore their own saved phase, order, and deadlines. [Worksheet checkpoints](videosession-(video-units-and-adaptive-logic)#worksheet-checkpoints)
- `GlobalExperimentStates` holds sparse control-plane state: unit bootstrap, mapping/signature setup, schedule artifact storage, and other non-trial resume metadata. The browser saves changes through authorized server methods. Direct collection inserts and updates are denied. Progress-backed participant return uses the saved state.
- Ordinary per-trial or per-question experiment-state writes are intentionally avoided.

SPARC continuation replays canonical document events for the authenticated learner, TDF, unit, and page, with course-assignment scope when applicable. `sessionID` identifies the attempt that wrote an event; it does not delimit durable document continuation. Authors supply `sparcPages[].pageId`; runtime derives `pageKey` and nested state addresses. Keep those IDs stable and use the app's `sparcRuntimeState.ts` hydration/replay boundary instead of treating model-practice history as document state.

### SPARC documents and productions

Use the [TutorScript syntax reference](TutorScript-Syntax-Reference#language-reference) for the document and rule language and the [SPARC prompt index](TutorScript-Syntax-Reference#sparc-runtime-prompts) for the prompts that realize instruction, assess responses, and give feedback.

The machine-readable authoring catalog is maintained in `learning-components/units/sparcsession/sparcAuthoringCatalog.ts`. Editor integrations should use it directly rather than copying tables from this page.

For implementation work, document replay belongs to `learning-components/units/sparcsession/sparcDocumentReplay.ts` and `sparcStateReplay.ts`. The app's `sparcRuntimeState.ts` and `unitEngineService.ts` load and hydrate durable history through `getSparcHistoryForUnit`.

SPARC TutorScript has these related layers:

| Layer | Purpose | Source |
|-------|---------|--------|
| Trial display | Learner-facing SPARC display payload, including `nodes`, `behavior`, `workingMemoryFacts`, `productionRules`, and `response` | `learning-components/trial-displays/sparc/SparcTrialDisplayAdapter.ts` |
| Authored document | Runtime document graph with stable node addresses, state, rules, replay, and validation | `learning-components/units/sparcsession/sparcSessionContracts.ts` |
| Editor catalog | Palette entries and schemas for authorable nodes, groups, layouts, and rule objects | `learning-components/units/sparcsession/sparcAuthoringCatalog.ts` |
| Visual editor | Editor orchestration, node palette, selected-node controls, rich text, and rule editing | `mofacts/client/views/experimentSetup/sparc/SparcAuthoringEditor.svelte` and its neighboring editor components and helpers |
| AutoTutor actions | Response evaluation and move generation invoked by runtime-owned productions | `learning-components/units/sparcsession/sparcAutoTutorRuleRuntime.ts`, `sparcDynamicInstructionRules.ts`, and `sparcProgressiveScaffoldingRules.ts` |
| Rule execution and replay | Fact matching, rule ordering, effect execution, and reconstruction from retained history | `learning-components/units/sparcsession/sparcProductionRuleEvaluator.ts`, `sparcDocumentReplay.ts`, and `sparcStateReplay.ts` |
| Model progress | Shared model-practice updates, model target identities, and progress snapshots used by SPARC and learning sessions | `learning-components/runtime/modelPracticeRuntime.ts`, `learning-components/models/adaptive-logistic/modelProgressProvider.ts`, and the document progress UI in `SparcSessionSurface.svelte` |

## SPARC execution and persistence

For instructional policy, assessment meaning, and retrieval thresholds, see the [SPARC instructional cycle](SPARC-Instructional-Cycle-Specification). This section describes the implementation contracts needed to preserve that behavior.

### Durable SPARC responses and assessments

Categorized SPARC saves the student's submitted answer before assessment starts.
The response event binds the answer to its question and saved instructional
context. Its submission checkpoint adds the learner utterance and locks the response
controls, but does not award credit or advance the assessed-turn count.

Reload restores the accepted answer even if scoring failed or never finished, and
continues assessment from the saved response and pre-response context. Once assessment
is saved, resume reuses it and finishes only missing feedback or instructional work.
Saved questions, support and decisions retain their identities. Retries
do not create another accepted answer; conflicting concurrent writes fail explicitly.

Older assessment-owned answers remain readable. Durable recovery
begins when the server stores the submission; it does not cover unsubmitted typing
or a request that never reached the server.

The progress card updates scores and turn count as soon as the assessment batch is durably accepted, while feedback and the next instruction may still be in preparation. Failed assessment writes do not publish credit. Response controls and completion navigation continue to wait for the pending tutor turn to finish.

An interrupted instructional decision restores its accepted assessment context and candidate diagnostics before generating remaining components. Its decision checkpoint owns the decision state, and generated completion records do not repeat that state. Original and resumed executions therefore write identical component and completion records when they overlap; genuinely conflicting history remains rejected. Completed saved cycles are reused without rewriting them.

Instructional-cycle assessments save one history row per changed KC coverage or misconception-support value. Unchanged scores carry forward when history is replayed; an absent score has a zero baseline. Returning an active misconception to zero is a change and is saved. A separate assessment marker retains the learner response and turn/controller facts. The score changes and marker commit together in one Mongo transaction, so an assessment cannot be partially accepted. Stable transition identities make identical retries idempotent and conflicting retries fail explicitly.

Loading reconstructs the current score state alongside conversation, selections, controller state, and model state. Existing bundled assessment histories remain readable without rewriting them. If a later model update or generation step is interrupted, resume reuses the accepted assessment without another scoring call or duplicate model gains. Per-record limits are 16 KiB per component extension and 32 KiB wire payload. Assessment batches are bounded at 256 rows and 1 MiB and require the configured Mongo replica set; no sequential-write substitute is used. Technical ownership is documented in the main repository's `docs/sparc-instructional-cycle.md`.

Saved-conversation restoration uses the retained-history snapshot to hold the initial
conversation hidden and inert until content checks and image decoding settle. It then
reveals the same mounted nodes after layout; the existing loading status is shown while
preparing them. Failures remain inline and failed figures still block their questions.
New tutor output renders progressively. Restoration also covers a saved first question with no learner answer.

An explicitly authorized correction of an unanswered saved question appends a new
canonical state transition with the same question node ID. The original question and
its library version remain in the journal; the corrected version becomes active on
display, answer binding, and dialogue-context replay. This does not rescore prior work.

After generation failure, reload continues an unfinished accepted instructional event
under its original attempt and event identities. Assessment, feedback, and already saved
components are reused. Completed events restore without further generation. Text-size thresholds are advisory. Oversized generated prose is retained and reported in the [Recoverable Warning Log](Admin-Reference#recoverable-system-warnings).

### Instruction composition checkpoints

The canonical event journals `instruction:composed` before media resolution,
`instruction:resolved` after a requested visual succeeds, and
`instruction:accepted` after library acceptance. The composed checkpoint holds
the brief; resolved checkpoints hold the media; the accepted checkpoint appends
both display nodes together and immediately refreshes the visible instruction,
while the question is still generating and response controls remain disabled.
Written instructions advance directly from composed
to accepted. Each save is awaited before the next operation. The learner can respond once the question is saved and the instructional cycle is complete.

Retries and reloads use the last durable checkpoint, preserving the explanation
and its brief instead of regenerating completed work. Lost publication
acknowledgements use the existing accepted library decision. Old incomplete
unpaired moves are not resumed as matched instructions. Historical completed
nodes remain readable. Navigation guards discard late UI updates from another
scope. Loading messages are Preparing instruction, optional Preparing visual
support, and Preparing question; display order remains explanation, support,
question.

### Instruction-library search and publication

Failed browser retrieval attempts stop their subscription and observer, clear
partial vectors, and leave the category cache. A failed categorized-dialogue
initialization exposes the existing localized Try again action. Each explicit
attempt reinitializes the failed work; there is no automatic retry loop or
substitution for invalid data. The learner cannot submit before initialization
succeeds.

Practice search and vector caches are browser-owned. A live vector publication
authorized for the caller's lesson access initializes each category index when an
actual component request first needs it, transferring IDs and vectors only. The
component type and question format determine the index;
startup does not preload unrelated categories. Later requests reuse the cache.
Database selectors define category membership;
the local search ranks qualifying instructions by similarity and breaks ties by entry ID.
The server checks each candidate until it accepts one or the search is exhausted. The [retrieval reference](SPARC-Instructional-Cycle-Specification#finding-reusable-instruction) defines thresholds, content boundaries and the descriptive role of language and persona metadata.
Changes and removals update the local index; account changes clear cached vectors.

Query embeddings are cached locally after completion. The server proxies only
secret-bearing provider operations and handles content/decision/history persistence
and exact-ID content reads. Independent misses independently generate copies:
practice uses no generation locks, 500 ms polling, cross-call promises, video-first
search or second image search. Existing saved decisions still restore the content
already presented to that learner. Administrative curation and browsing locks are
separate maintenance operations.

A local miss calls the same lesson-authorized lookup with no selected catalog
entry. The server checks the exact event for an accepted decision, then issues
generation input when none exists. A miss creates no pending request record.
An accepted hit fetches the exact selected ID. The server marks removed or
unavailable candidates so the browser can try the next qualifying result.
Other lookup errors stop the turn.

Publication validates newly generated content under the authenticated account
and retains the decision that wins. If publication succeeds before history
saves, the next exact-event lookup can recover that accepted content. Canonical
history records each presentation. Component writes are awaited and assessment
batches retain atomic, idempotent persistence.

Visual primitives skip both primitive search and query embedding before their
brief is generated. The later combined image/video search remains the only visual
search. When storing the visual component, the server reuses the selected media's
existing vector for catalog browsing; it never stores an empty placeholder vector.
Authored assessment target vectors, when more than four misconceptions require
selection, are prepared alongside library caches during initialization. Scoring
uses the same completed-vector cache. Generation, provider retry and cache retention remain governed by their respective owners.

See the [instructional retrieval reference](SPARC-Instructional-Cycle-Specification#finding-reusable-instruction) for reuse behavior and [Shared instructional content library](Admin-Reference#shared-instructional-content-library) for inspection and curation.

### Assessment requests and provider concurrency

Fixed grading instructions and a fixed response schema preserve reusable prefixes
across KCs and formats. Append-only assessment dialogue comes before changing
target/evidence data. Unknown and duplicate evaluation identities remain rejected
against the selected subset by the evidence reducer. The existing prefix-caching
setting still controls session routing affinity; provider-reported cache reads/writes
are the evidence of actual reuse. Provider cache requirements and expiry still apply,
so stable prefixes do not guarantee hits.

Agent feedback and instruction generation overlap after durable assessment.
Authorized SPARC provider calls release the connection's DDP queue before awaiting
provider output, after authentication, quota, and policy-role checks.
A transient `instructional.feedbackStarted` fact permits selection, while the cycle owner gates
instructional persistence/display and turn completion on saved feedback. Student menus
still follow feedback. Resume retains accepted decisions and content. Unchanged model
gains/OET and untouched default expectations create no model-history records; comparison
against model observations preserves recovery after an interrupted write.

### Turn orientation generation

The application uses a dedicated production phase after instructional selection
and a separate generation prompt. That phase cannot change the selected target,
scores, or criterion. The prompt reviews the last five bridges and adjacent
feedback to avoid repeated openings, praise, or generic purpose statements.
Generated bridges are saved with the turn separately from reusable instructional content. Stable
labels and factual progress counts are navigation metadata. Retry and reload
restore accepted output; failures remain visible through existing recovery.
Orientation is excluded from assessment evidence. The authoring field is optional;
it does not change targets, scoring, or advancement criteria.

Orientation mode controls how new text is composed. All modes share the same library
of saved instructions, questions and visual assets. Feedback and evaluation run fresh for each new answer and never enter library lookup or publication. Earlier text may include
its own introduction. Accepted decisions and saved conversations retain their original output.
An older selected instruction that is only partly generated also finishes under
its saved realization contract, without injecting a new bridge during retry.
The next instructional selection uses the current lesson setting.

### Conversation rendering

The conversation owns scrolling and descendant positioning. Follow new output only while the learner is within 48 CSS pixels of the bottom; scrolling away preserves reading position and keyboard focus. Clean up observers and scheduled callbacks on unmount. Touch focus targets the response region without opening the keyboard. Keep the outer surface stationary and Progress visible when focusing an answer.

Render instructional prose as sanitized Markdown with GFM tables. Treat a whole-document md/markdown fence as an envelope; retain other code fences. Learner responses and option labels remain plain text, and text cannot inject media or controls. The saved-asset renderer owns figures. Preserve learner line breaks without template whitespace. Restore saved conversation nodes after content checks and image decoding settle. During new output, expose only the ready prefix in explanation/support/question order; image failures block the question, while video support requires the checked player shell rather than completed playback.

Administrative production diagnostics use an asterisk attached to each output. Hover, focus, or tap opens the overlay; Escape or outside click dismisses it. Do not expose diagnostics to ordinary learners or write learner state during inspection. Visual sizing, color, focus and responsive layout follow the [central theme](#central-theme-authority).

## Main Runtime Files

Use these first when you need to understand behavior:

- `mofacts/server/methods/`
- `mofacts/server/publications.ts`
- `mofacts/common/lib/openRouterClient.ts` (shared provider request boundary; server code must not import browser implementation helpers)
- `mofacts/common/Collections.ts`
- `mofacts/client/views/experiment/svelte/components/ContentSurface.svelte`
- `mofacts/client/views/experiment/svelte/services/sessionSurfaceMode.ts` (surface selection and shared shell policy)
- `mofacts/client/views/experiment/svelte/components/SparcSessionSurface.svelte` (SPARC node actions, dialogue submission, and document progress UI)
- `mofacts/client/views/experiment/svelte/services/sparcProductionRuleEvaluation.ts` (app integration for production-rule evaluation)
- `mofacts/client/views/experiment/svelte/machine/contentRuntimeMachine.ts` (shared lifecycle)
- `mofacts/client/views/experiment/unitEngine.ts` (app dependency facade)
- `learning-components/units/sparcsession/sparcAutoTutorRuleRuntime.ts` (response events, registered evaluation/generation actions, and awaited production execution)
- `learning-components/units/sparcsession/sparcProgressiveScaffoldingRules.ts` (runtime-owned instructional productions)
- `mofacts/client/views/experiment/svelte/services/sparcAutoTutorRuleCommit.ts` (completed-turn persistence)
- `learning-components/units/createUnitEngine.ts`
- `learning-components/units/UnitEngineRegistry.ts`
- `learning-components/trial-displays/sparc/sparcTrialDisplayEvaluation.ts` (SPARC display response normalization, intent evaluation, and feedback matching)
- `learning-components/content/response-assessment/responseAssessment.ts` and `content/response-normalization/learnerResponseNormalization.ts` (pure answer comparison and normalization)
- `mofacts/client/views/experiment/learnerResponseAssessment.ts` (app policy and localized feedback projection; `getDisplayAnswerText` selects the authored display answer)
- `learning-components/content/tdf/runtimeStimulusInterpretation.ts` (stimulus interpretation); `mofacts/client/lib/runtimeStimuli.ts` supplies app context
- `mofacts/client/lib/currentDeliverySettings.ts`, `studentPerformanceRuntime.ts`, and `themeRuntime.ts` (separate app runtime owners)
- `learning-components/models/adaptive-logistic/selectionPolicy.ts`
- `learning-components/models/adaptive-logistic/probabilityCalculation.ts`
- `mofacts/client/views/experiment/svelte/services/cardRuntimeState.ts`
- `mofacts/client/views/experimentSetup/contentUpload.ts`
- `mofacts/client/views/experimentSetup/apkgWizard.ts`

## Data Model

Primary collection groups:

- learning and course data: `Tdfs`, `Items`, `Histories`, `Assignments`, `Courses`, `Sections`, `SectionUserMap`
- experiment/session state: `GlobalExperimentStates`, `UserTimesLog`, `UserMetrics`, `UserDashboardCache`
- content/assets/config: `Stims`, `itemSourceSentences`, `DynamicAssets`, `DynamicSettings`, `DynamicConfig`
- security/audit/utility: `PasswordResetTokens`, `AuditLog`, `ErrorReports`, `UserUploadQuota`, `ClozeEditHistory`

Important relationships:

Course assignment authority comes from `Assignments` and `SectionUserMap`, not a copied list in learner `loginParams`. Dashboard caches are derived summaries. Rebuilds must use projected history fields, bounded cursor batches, supporting indexes, and progress reporting; listing pages must not hydrate full TDF/stimulus documents. History-write diagnostics may report timing, payload size, field presence, and event category, but must not log raw learner values.

### Dashboard progress

Practice history saves do not rebuild dashboard or course summaries. Dashboard
entry refreshes its history cache before reading dashboard or course snapshots;
last-used unit and resume state still save during practice. Dashboard cache
version 10 counts a completed SPARC response and worksheet answer observations. Intermediate
checkpoints, per-KC evidence copies, and worksheet lifecycle rows are excluded.
Older cache totals rebuild on dashboard access.

Dashboard entry normally applies only newly committed history to lessons with new activity. Each accepted history row receives a per-user `historySequence` atomically with the server-only `HistoryCommitState` counter; duplicates receive no new position. The dashboard reads the range after `lastHistorySequence` and commits totals plus the processed position in one snapshot transaction. It retains unchanged lesson statistics and preserves the existing distinct-item/day and SPARC counting rules. The cached `historyTdfTargets` records which root each source lesson contributed to; a changed grouping encountered with new activity triggers an explicit repair. Full reconstruction is reserved for initialization, old/incomplete caches and repair, including reset, archival and restore. Existing histories require no backfill. See the public repository's `docs/architecture.md` for ownership, indexes and verification.

- courses own sections and assignment rows. Sections own learner membership.
- TDF -> items -> histories
- user <-> section through `SectionUserMap`
- per-user runtime control state lives separately from lesson definition data, but committed trial/question behavior should be recoverable from `Histories`

Notes:

- Meteor 3 server code should prefer async collection APIs.
- JS variable names and Mongo collection names do not always match.
- `DynamicSettings` still uses the historical collection name `dynaminc_settings`. Admin screens change settings through their server methods. Direct collection updates from the browser are denied, including for administrators.

### Repairing older filename references

The registered administrator maintenance method `migrateFilenameTdfReferences` is a separate repair for older `UserTimesLog` entries with a filename and no canonical ID. It defaults to dry run and pages by log document ID. An apply request requires explicit write confirmation and the reviewed batch fingerprint. Missing or ambiguous names stop that batch. It writes matched documents sequentially, so an apply stopped by a conflict can leave earlier documents changed. Review and reconcile each batch in a maintenance window with a restorable backup. The repair has no administration screen and changes only eligible time-log entries. TDF documents and historical trial IDs stay intact.

## API Surface

### Content and ownership

Content ownership transfer enters through `transferDataOwnership` and uses the lesson-family resolver in `tdfOwnershipTransfer.ts`. `tdfOwnershipTransferMongo.ts` validates and updates the complete family in one snapshot/majority transaction. The transaction checks canonical child IDs, condition filenames, owner matches, and outside parent references before updating ownership and incrementing each member's TDF revision. Run `node --test scripts/tdfOwnershipTransfer.test.cjs` from `mofacts/` for focused regressions. [Author workflow and effects of transfer](Quick-Start-Content-Creation#transfer-ownership)

Package upload clients share `mofacts/client/lib/packageUploadClient.ts`. `fileUploadPolicy.ts` distinguishes ZIP packages from lesson media and checks filenames, approved extension/MIME pairs, and required lesson/stimulus-set metadata. Upload intent and metadata do not replace server ownership checks.

`bootstrapPrivateRepoContentIfNeeded` is a separate development startup path. It checks for an empty lesson collection in nonproduction and needs a configured owner account already present. It reads bundled `stims/` and `tdf/` assets when available. The `private-repo` source key identifies those lessons independently of their displayed filenames. Use normal package upload for authored lessons on a deployment. [First administrator and content setup](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/deployment/first-admin-content.md)

Uploads use explicit DDP transport through the maintained local `mofacts/packages/ostrio-files` package. The authenticated invocation owns upload identity; continuation, finish and abort require the persisted pending owner, including after reconnect/restart. HTTP upload returns 410, missing owners require a fresh upload, and completed-file deletion stays in guarded asset methods. See [upload ownership and transport](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/uploads.md) and the package's maintenance record before upgrading it.

The shared [AI Content Creator pipeline](#ai-content-creator-pipeline) owns source extraction, generation, review and working drafts.

### Content Upload metadata cache

`contentUploadMetadata` supplies authenticated, projected metadata through Meteor Change Streams.
The server owns access checks, indexed dependency observation and batched asset-count queries;
the browser owns table summaries, ordering and pagination. `client/lib/browserSnapshotStore.ts`
is shared with the Practice menu, whose versioned snapshot keys and refresh semantics are preserved.
Content Upload keeps its own per-user snapshot, displays it immediately on navigation/reload, and
reconciles complete membership before persisting initial live data. Subsequent changes update
only affected summaries. The application logout hook clears upload snapshots even when the page
was not opened in that session. Page destruction stops observers; reconnect reconciles membership.

Only compact metadata is retained: no API-key values, full lessons, stimulus bodies, media bytes
or learner records. Cached display never authorizes an action. Storage/sync failures are reported
inline with retry. There is no polling or secondary data-loading path. Details/media remain lazy.
The cache contract is implemented by `contentUploadMetadata` and `client/lib/browserSnapshotStore.ts`. Isolated checks run with
`node --test scripts/contentUploadCache.test.cjs`; live reactivity requires the supported Meteor
runtime. The cache is derived metadata and does not own content schemas.

### Management interfaces

Management UI uses shared primitives under `mofacts/client/lib/adminUi/` for asynchronous commands, loading/empty/error states, disclosures, inline confirmation, template lifetime, and route presentation. `managementRoutePresentationPolicies.ts` names authenticated routes, allowed roles, page titles, and shell modes. Reuse these owners when adding a management page; server authorization remains required independently of route visibility.

Use `scopedAsyncCommandRegistry.ts` to keep repeated row/card command results attached to their record; keep page loading in its separate loadable state. Inline status and confirmation belong beside the triggering control. The shared confirmation controller owns focus restoration and the trigger's ARIA relationship, and shared status templates announce feedback to assistive technology.

The principal method families are:

- auth/user management
- content upload and editing
- assignments and class management
- experiment/runtime state
- reporting and data export
- theme/help-page/admin utilities

High-value methods to know:

- `processPackageUpload`
- `saveTdfStimuli`
- `saveTdfContent`
- `copyTdf` validates family identities and inserts its complete copy in one snapshot/majority transaction. [Copy effects and author workflow](Quick-Start-Content-Creation#package-identity-copies-and-updates)
- `downloadDataByTeacher`
- `downloadDataById`
- `insertHistory`

Anki and Canvas extraction and conversion run in the browser before packaging. The importers hand off the resulting ZIP to the shared package upload client. [Authoring and import workflows](Quick-Start-Content-Creation#import-formats-and-media)

### Course access and reporting

Ordinary private course lessons require a current assignment. Removing an assignment ends course-based access, and reassigning it lets the learner use their saved progress. Separate lesson sharing and experiment participants’ progress-backed passwordless return continue to work. Course sign-in saves navigation state only.

Course startup does not convert historical assignments. Assignments without a supported `lesson` or `progressive` type are retired and must be recreated through the current assignment editor; current-format assignments remain usable. Creation and editing validate the current contract and invalidate course snapshots. Retained migration checkpoints and plan fields are inert and are not resumed during startup. See the public [assignment creation and retirement contract](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/course-assignments.md#assignment-creation-and-retirement-contract).

Instructor reporting obtains each lesson name and effective due date from the instructor-scoped course assignment query. An assignment date takes precedence over the authored lesson date.

### Data export and bounded reads

The owned-history HTTP handler revalidates the requested scope before preparing rows and again before writing headers. Projected reads group up to 500 lesson IDs with 500-row cursor batches. `boundedExternalSort.ts` owns scratch storage and merge limits; `serverStartup.ts` calls its abandonment cleanup. The personal-history handler has its own authenticated-account scope. [Download permissions, ordering, and scratch file handling](Data-Output#choose-what-to-download)

`filteredUsers` retains bounded page membership and publishes live role assignments only for those page users, projected to the fields consumed by the role UI. The obsolete `userHistory` publication and `getOutcomesForAdaptiveLearning` method are removed. Use the incremental dashboard cache for dashboard progress. Adaptive transitions use `getAdaptiveOutcomeRows` for the latest authorized outcome per stimulus. Model hydration retains ordered observations for active clusters. The SPARC management browser uses `listSparcInstructionalComponents` for instructional content and images.

### Publications

Important publication groups:

- `tdfForEdit` is the owner-only full editor publication. `tdfForContentUploadDetails` supplies projected details to owners and explicit recipients. `saveTdfContent` and `saveTdfStimuli` use the separate `userCanManageTdf` owner-or-shared mutation policy. Only the owner may change a saved lesson credential through the editor. [Lesson access and ownership](Quick-Start-Content-Creation#lesson-access-and-ownership)
- `userExperimentState` applies participant scope. `currentTdf` requires independent access to the specified lesson. Course launches use the assignment-aware read.
- `lessonRouteData.ts` owns instruction and content subscriptions. The scoped `files.assets.all` request supplies media metadata for the active lesson, resolved condition or authorized progressive prefix. Leaving the route releases the handles.
- assets/settings/theme: `assets`, `settings`, `theme`, `themeLibrary`

When documenting or changing a method, capture:

1. auth/roles required
2. input shape
3. return shape
4. side effects
5. failure cases

## Card Runtime and State Machine

The app dispatches through the engine lifecycle to prepare and commit the next trial, advance after an answer, report completion, project the display question index, and clear prepared state. Keep selection and progression in the owning engine. [Learning component registration](#learning-component-registration)

The experiment card flow is a high-risk area. Treat changes here as architectural work, not routine UI polish.

SPARC document interaction and the standard response timer have separate ownership. Production-rule documents suppress the standard timeout. Static nodes alone leave it active. Timed worksheets use their own work and review clocks. See [Interpreting retained H5P data](Data-Output#interpreting-retained-h5p-data) if an older export contains H5P events.

Core flow:

1. the active unit engine selects and prepares the next trial
2. content preloads and display state is set up
3. the question starts fading in; trial timers are anchored here, before input may open
4. surface-specific submission becomes a canonical response event for evaluation
5. feedback/study/transition logic runs
6. history commits and the unit lifecycle determine the next trial or unit transition

The machine distinguishes idle, presentation, awaiting input, review/study, feedback, transition, video, and error phases. Exact state names and nested transitions live in `machine/constants.ts` and the `contentRuntimeMachine*` files; inspect those definitions before sending an event or adding a guard.

Fade-out completion belongs to an invoked actor in `transition.fadingOut`. The app injects a DOM-bound wait that observes the outgoing element's opacity animation and verifies its hidden final state. The machine's `onDone` guards perform the existing prepared-card handoff or clearing; `onError` handles genuine animation/element failures. State exit aborts the wait, so a late completion cannot advance another card. A wall-clock deadline must not classify browser rendering throttling as a lesson failure. Configured zero-duration fades complete after the DOM update confirms the outgoing card is hidden. Animation completion must preserve theme ownership, history finalization order and next-card selection. Native transition events remain diagnostic and cannot separately commit a trial.

Use these rules when editing trial behavior:

- input should only be accepted in input-accepting states
- speech recognition should not restart during feedback or transition phases
- fade-out/fade-in boundaries are part of runtime correctness, not just animation
- response timeout resets are explicit user-activity events, such as text input activity, voice start, and speech-recognition retry/error activity
- TTS may extend an expired timer until active playback completes, but it must not restart a full configured timer
- surface destruction must stop actors, subscriptions, timers, media, and event handlers; verify ownership before adding another cleanup guard

For timestamp provenance and export calculations, use [Interpreting Trial Timing](Data-Output#interpreting-trial-timing). Trace the UI event, state-machine timestamp, history field, export mapper, and TSV column separately. The exporter can reconstruct `Time` for older records that lack `problemStartTime`; client logging code alone does not establish the exported value. The current reveal-anchored response timer also differs from the older deployed `cardMachine` audio-gated timer documented there. Keep collection-build behavior distinct from the current source contract.

## Card State Ownership

Card state is divided into domain services under the Svelte runtime's `services/` directory, including timing, readiness, progression, audio, speech input, score, display, and SPARC state. Use the owning service rather than adding direct mutations in unrelated modules.

| Concern | Owning service |
| --- | --- |
| Active display, answer, and display indices | `activeTrialDisplayRuntimeState.ts` |
| Reveal/input readiness | `trialReadinessState.ts` |
| Trial and feedback timestamps, timeout handles | `trialTimingState.ts` |
| Question cursor | `trialProgressionState.ts` |
| Recording, transcription, and audio locks | `audioRuntimeState.ts` |
| Feedback values and lifecycle | `feedbackRuntimeState.ts` |
| Score display and scoring flags | `scoreRuntimeState.ts` |
| Hidden-item visibility | `hiddenVisibilityRuntimeState.ts` |
| Video state | `videoRuntimeState.ts` |

`unitEngineRuntimeContext.ts` adapts these services to explicit learning-component capabilities. Its Session read/write allowlists define the permitted boundary. Components should not reach into app internals or acquire a general state-store object.

State buckets you should think in:

- card UI state
- speech-recognition state
- trial-state-machine state
- timeout/timer state
- shared Session-backed lesson/runtime state

If you need a new state value, prefer:

1. an existing store or facade
2. a narrowly scoped new accessor
3. direct raw Session usage only if there is a clear reason

## Maintaining runtime boundaries

- server methods are split under `mofacts/server/methods/`, but runtime-facing method changes are still high-risk
- content launch, resume, history identity, and shared lifecycle transitions remain high-risk boundaries
- Blaze and Svelte coexist, which makes contribution targeting non-obvious
- root `learning-components/` is executable TypeScript; unit engines and trial-display adapters register through explicit learning-component manifests
- canonical history rows carry `historySchemaVersion: 1`; standard trials use the shared history service, AutoTutor writes through its history runtime capability, and app-owned persistence validates the canonical envelope before storage. Historical H5P envelopes remain readable.
- some older planning docs in the repo describe future intent, not current truth

## AI Content Creator pipeline

Creator and the administrator's Prompt Lab share `runAiContentPipeline`, the request builder, stage contracts, and server executor. Creator owns author inputs, editable review, browser drafts, and save. The Lab exposes prompts, schemas, retries, and traces. They use separate scoped request adapters for their respective permissions. [Creator workflow](Quick-Start-Content-Creation#ai-assisted-creation) · [Prompt Lab](Admin-Reference#ai-content-prompt-lab)

`createOpenRouterRegistration` in `mofacts/server/methods/openRouterMethods.ts` owns the provider method handlers and their registered authorization policies. `serverComposition.ts` consumes the same bindings for the startup registry. The Creator requires an authenticated account and uses deployment provider settings. Lesson execution additionally uses its own lesson access, policy and quota checks.

### Strategy and source authority

One run has a universal prompt type, text or image, and text responses. The interpretation stage supplies the subject and selects a strategy before retrieval. Generated and supplied tables use one bounded structured call; source definitions, field mappings, and images use Wikipedia. An unsuccessful strategy does not silently switch sources or prompt modality.

A generated or supplied table contains 1–250 rows. An exact-count request must match that count. Blank fields, duplicate normalized prompts, extra fields, and count mismatches reject the complete result. Supplied-table cleanup can change spelling, punctuation, capitalization, or order without adding, dropping, or changing the meaning of rows. Table provenance records the generation trace and review notice rather than fabricating Wikipedia provenance.

For a Wikipedia run, the application constructs `list <subject>` and retrieves at most three real search candidates. The evaluator selects one supplied candidate ID using the available title, snippet, and lead evidence. An article containing the needed list remains eligible even if its title does not begin “List of.” The application retrieves that page by ID and extracts bounded table, list, and gallery regions, excluding navigation and unrelated page furniture. Field-mapping runs require a region with at least two fields.

The selected region defines the complete item set. Each entry retains its source locator, displayed response, separate normalized key, and structurally associated file and article links. AI choices reference supplied opaque IDs. Reject unknown IDs, duplicate rankings, extra fields, or a selected image inconsistent with its ranking. Model-returned names, URLs, filenames, licenses, and attributions are not source authority.

### Producing text pairs

For definitions, the application supplies each response term and asks for an identifying prompt. The definition must be nonempty, specific, and free of the response or revealing source aliases under normalized comparison. A failed item remains unresolved while other items remain available.

For source-field mapping, one request selects distinct prompt and response field IDs from retrieved headers and samples. The application copies exact row values in source order without per-item generation. Blank selected values or duplicate prompts remain unresolved. No transformation or invented replacement value repairs a source row.

### Acquiring images

The image requirement applies to the entire run. Each item first offers files structurally associated with its own list entry. Candidate evidence includes the filename, caption, alt text, surrounding text, metadata, and role. A text-only evaluator ranks supplied IDs for the requested image role; it does not inspect pixels or assess visual coherence across the finished set.

If no direct image is appropriate, use the entry's canonical article link. A unique identifying link can be resolved directly; ambiguous links require selection among supplied candidates. Inspect only that selected page's embedded or linked Wikimedia files. If the link or evidence remains ambiguous, retain an unresolved item.

Canonical hydration supplies the file-page ID, title, rendition URL, dimensions, MIME type, and attribution. In recorded rank order, each candidate must pass license and attribution checks, supported type and size checks, download validation, and browser WebP preparation. A rejection records its reason before trying the next ranked candidate. Unusable items remain in the final review. Review-time replacement images use the same image preparation and naming owner.

### Deterministic filename patterns

After one image has been individually validated and acquired, compare later hydrated response-bearing filenames with earlier validated images before semantic evaluation. Two different items establish a pattern only when they use the same source branch, each basename contains its displayed response once, and their normalized prefix, suffix, and extension agree.

The application adopts at most one pattern. It inserts each remaining unmodified response between that prefix and suffix and resolves predicted `File:` titles through Wikimedia in batches of at most 50, with normalization and redirects. A successful response must contain a real canonical file-page ID and `imageinfo`. Canonical resolution replaces semantic evaluation for these matches, but all license, attribution, type, dimension, size, download, and conversion checks still apply.

A mismatch during seed collection does not disable later inference. Each subsequent hydrated item can establish the pattern. After the batch, queued missing or unusable matches and unresolved seed items receive one individual direct/detail attempt in source order. Without a pattern, items use individual resolution throughout. Traces retain inference comparisons, predicted and canonical titles, acquisition failures, and unresolved reasons.

### State, review, and ownership

The versioned working record retains stage objects, provenance, explicit unresolved items, and browser-local image assets. The complete source list or validated table remains visible in review. Save requires all required outputs; it publishes the smaller lesson/package contract rather than the complete diagnostic trace. A deterministic review title uses the interpreted subject, actual item count, and session mode. Lesson titles retain spaces while package filenames are sanitized independently.

Upstream input or prompt changes invalidate downstream results. Revision guards reject late responses from cancelled or superseded work. Working-record compatibility is validated explicitly; invalid versions are not interpreted as a different workflow. The current contract and exact fields belong to `mofacts/common/aiContentContract.ts`, including `AiContentIntent`, `WikipediaListEntry`, `WikimediaImageCandidate`, `AiContentItemResolution`, `AiContentPairProvenance`, and `AiContentWorkingRecord`.

| Owner under `mofacts/` | Responsibility |
| --- | --- |
| `common/aiContentContract.ts` | Versioned input, working, pair, provenance, and save contracts |
| `client/lib/aiContentPrompts.ts` | Stage instructions, builders, schemas, and response validation |
| `client/lib/aiContentWikipediaSource.ts` | Search, page/region extraction, source entries and canonical links |
| `client/lib/aiContentWikimediaFiles.ts` | Canonical file hydration, attribution, rendition acquisition |
| `client/lib/aiContentOpenRouterClient.ts` | Scoped authenticated stage requests and telemetry |
| `client/lib/aiContentPipeline.ts` | Strategy, stage transitions, direct/detail/pattern resolution and final assembly |
| `client/lib/aiContentImageAssets.ts` | Image validation, browser conversion, filenames and preview assets |
| `client/lib/aiContentWorkingStore.ts` | Serialized browser working-state and image retention |
| `client/lib/aiContentDraftBuilder.ts`, `aiContentPackageSave.ts` | Deterministic lesson construction and final save |
| `client/lib/aiContentPromptLabState.ts` | Stage settings and named checkpoints |

Keep provider credentials and calls on the server. Safe parsing, retrieval orchestration, conversion, and editable review remain with their client owners. Changes to this boundary should exercise supplied-ID rejection, source extraction, answer leakage, complete-table validation, direct/detail images, pattern exceptions, attribution rejection, stale revisions, and Creator/Lab parity. Use the repository's supported checks and record the actual scope and outcome of verification with the change.

## Reproducible development and verification

Meteor's pinned release owns the official DDP and Rspack packages. Install application dependencies from `mofacts/package-lock.json` with `npm ci` in the supported Linux environment; Meteor installs its package dependencies during plugin compilation. Do not run the retired local Rspack dependency installer or restore local DDP/Rspack copies that shadow the release. [Local Install](Local-Install) owns the development setup and exact toolchain.

The Docker builder selects the application's `.meteor/release` before installation and checks Meteor, Node, npm, and Undici versions. Source-capture and manifest checks compare inputs before and after compilation and bundling. A dependency update must change reviewed source and locks; synchronization errors cannot be suppressed by excluding those inputs.

The acquisition boundary excludes generated Ostrio npm metadata and
WebGazer public assets (`mofacts/packages/ostrio-files/.npm/` and
`mofacts/public/webgazer/`). Their source declarations, asset-preparation script,
licenses and dependency pins remain captured. CI verifies this with the actual
Docker acquisition target and still rejects altered tracked shrinkwraps.

The captured test workspace also includes the exact public workflow, guide and
hotfix/Compose fixtures read by the Meteor harness. They are reviewed supplemental
inputs with their own digest. CI runs that harness inside a captured workspace to
check that its input closure is complete; private settings and local state remain
excluded.

The CI Meteor harness also retains bounded server/browser outcome records,
joined to the verified source and supplemental-input digests and GitHub
commit/run/attempt. Missing discovery or incomplete execution fails the harness;
pending tests remain explicit. These outcome records are observations. They do not by themselves authenticate evidence, establish required-test coverage, or prove that a released image is the tested artifact.
See the [development guide](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/development.md)
for the output-file contract and artifact details.

Rspack's `_build`, public/private `build-assets` and `build-chunks`, and `.rsdoctor`
output trees also stay outside source acquisition, including standard local-directory
suffix variants. Compiler source, configuration and locks remain included, and
the acquisition regression covers these generated output families.

For authorized local MoFaCTS browser diagnostics, use the MCP sidecar workflow in `mofacts-mcp-sidecar/README.md`. From the repository root, `mofacts-mcp-sidecar/scripts/check-localhost-sidecar.ps1` inspects status without starting services. `-Start` or `-Restart` are separate service operations. A needed start provisions its dedicated local read-only MongoDB account and retains credentials in ignored local state. It must not receive production or app-user credentials.


## Dependency and Change Policy

- use `npm ci`, not `npm install`, for reproducible installs
- keep dependency updates focused
- prefer explicit image/version tags over floating `latest`
- run `npm run lint` and `npm run typecheck` before merging TypeScript-bearing app changes
- root `learning-components/**/*.ts` and `examples/**/*.ts` are included in the repository checks
- treat auth, upload, export, and runtime-trial changes as high-verification areas

## Contribution Targeting

- default new UI work to the active Svelte direction only when the feature area already lives there
- trace the active route, mount, selected surface, unit engine, and service before choosing where to change behavior
- for content/import/export changes, update the user-facing wiki pages in the same change when behavior changes

## Related Pages

- [Local Install](Local-Install)
- [Deployment Guide](Deployment-Guide)
- [Settings-json Reference](Settings-json-Reference)
- [Learning Algorithms Reference](Learning-Algorithms-Reference)
- [Troubleshooting](Troubleshooting)
