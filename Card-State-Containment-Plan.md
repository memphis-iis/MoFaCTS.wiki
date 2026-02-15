# Card State Containment Plan

**Status:** Planning
**Last Reviewed:** 2026-02-15
**Source:** `svelte-app/docs/CARD_STATE_CONTAINMENT_PLAN.md`
**Expires:** 2026-06-30 (unless renewed or replaced)

_Last updated: 2025-11-21_

This document expands the high-level â€œcontrol the global stateâ€ idea into an actionable plan for refactoring `mofacts/client/views/experiment/card.js`. The goal is to eliminate ad-hoc mutations of `cardState`, `srState`, `trialState`, `timeoutState`, and the scattered `Session` keys so the rest of the refactor can rely on predictable, testable abstractions.

---

## 1. Objectives
- Provide a single entry point (`CardStore`) for reading/writing card-level state.
- Make state dependencies explicit so autoruns, helpers, and services can declare what they consume.
- Harden lifecycle management (init/reset/destroy) to prevent leaked timeouts, dangling audio contexts, and stale state between cards.
- Prepare the codebase for follow-on work (trial state machine extraction, audio service isolation, etc.).

---

## 2. Current State Inventory
| State Bucket | Examples (line references are current as of 11/20) | Notes |
|--------------|----------------------------------------------------|-------|
| `cardState` (ReactiveDict) | `buttonTrial`, `recording`, `pausedLocks`, `displayFeedback`, `_debugTrialState`, `submmissionLock`, etc. (mofacts/client/views/experiment/card.js:182-233, multiple reads elsewhere) | Mutable everywhere; no ownership. |
| `srState` (ReactiveDict) | `audioInputModeEnabled`, `waitingForTranscription` (mofacts/client/views/experiment/card.js:185-216) | Used by speech-recognition autoruns/helpers. |
| `trialState` (ReactiveDict) | `current` state machine slot (mofacts/client/views/experiment/card.js:185, 1512). | Should be encapsulated with the trial FSM. |
| `timeoutState` (ReactiveDict) | Houses timeout metadata (mofacts/client/views/experiment/card.js:187, 2093). | Card uses wrappers to coordinate with `cardTimeouts.js`. |
| `Session` keys | `currentDeliveryParams`, `currentExperimentState`, `curTdfUISettings`, `hiddenItems`, etc. (spread through helper/event logic). | Most high-traffic keys now flow through facades (`DeliveryParamsStore`, `ExperimentStateStore`, `UiSettingsStore`, CardStore). Remaining raw keys are mostly routing metadata and legacy UI flags. |

Action (completed): captured a definitive list by grepping for `cardState.get`, `cardState.set`, etc. Re-run the Phase 0 commands whenever new state buckets appear so the CardStore schema stays authoritative. (The raw grep outputs are optional local artifacts and do not require a committed appendix folder.)

---

## 3. Target Architecture
1. **`CardStore` module** (new file under `client/views/experiment/modules/` or similar):
   - Owns the underlying `ReactiveDict`s.
   - Exposes typed getters/setters (e.g., `CardStore.getButtonTrial()`, `CardStore.setRecordingLocked(bool)`).
   - Provides derived selectors (`allowsInput()`, `isSpeechEnabled()`, `trialDebugState()`).
   - Handles lifecycle: `initialize()`, `resetForNextTrial()`, `destroy()`.
2. **State tokens/enums**: define constants for supported keys to avoid typos.
3. **Scoped event bus** (optional but recommended): `CardStore` can emit change events for non-reactive consumers (e.g., audio service).
4. **Session facade**: wrap frequently accessed `Session` keys in helper functions (`getCurrentDeliveryParamsSafe()`) and set them only through dedicated controllers.

---

## 4. Detailed Implementation Plan

### Phase 0 â€“ Source of Truth Audit
1. Generate reports for each state bucket (`cardState`, `srState`, etc.) with:
   ```bash
   rg -n "cardState\\.(get|set)" client/views/experiment/card.js > docs/cardState-usage.txt
   ```
2. Categorize each key:
   - Ownership (UI, audio, unit/engine, timeout).
   - Lifetime (per card, per trial, persistent across route).
   - Reactivity needs (does Blaze/reactive computations depend on it?).
3. Identify duplicates between `Session` and `cardState` (e.g., `displayFeedback`).

Deliverable: this document's state inventory and status notes list each key family with owner/lifetime context; update those sections when key ownership changes.

> _Status (complete)_: If you generate raw grep outputs (cardState, srState, trialState, timeoutState, Session get/set), keep them as local artifacts for posterity. Re-run the scripts if new state buckets are added.

### Phase 1 â€“ CardStore Skeleton
1. Create `client/views/experiment/modules/cardStore.js`:
   - Import `ReactiveDict`.
   - Instantiate internal dicts (`card`, `sr`, `trial`, `timeout`).
   - Export `CardStore` singleton with:
     ```js
     const CardStore = {
       init() { /* seed defaults */ },
       destroy() { /* clear dicts, timers */ },
       get(key) { return card.get(key); },
       set(key, value) { card.set(key, value); },
       // ...specialized helpers
     };
     ```
2. Define constants/enums for keys (e.g., `CardKeys = { BUTTON_TRIAL: 'buttonTrial', ... }`).
3. Move initialization currently at the top of `card.js` (lines 199-233) into `CardStore.init()`.
4. Update `initCard` to call `CardStore.init()` and `Template.card.onDestroyed` to call `CardStore.destroy()`.

> _Status (complete)_: `client/views/experiment/modules/cardStore.js` seeds all dicts within `initialize()`, exposes typed accessors, and `Template.card.onCreated/onDestroyed` invoke `CardStore.initialize()` / `CardStore.destroy()` to guarantee clean lifecycles.

### Phase 2 â€“ Accessor Migration
Iterate through features, replacing direct `cardState`/`srState` manipulation with store calls. Suggested order:
1. **UI flags & helpers** (button trials, submission locks, `displayFeedback`):
   - Replace `cardState.get('buttonTrial')` with `CardStore.isButtonTrial()`.
   - Update helpers/autoruns to import `CardStore`.
2. **Input pipeline** (`handleUserInput`, `stopUserInput`, etc.):
   - Centralize read/writes (timestamps, `userAnswer`, `pausedLocks`).
3. **Speech recognition** (recording state, locks, waiting flags):
   - Provide `CardStore.setRecording(bool)` and `CardStore.setRecordingLocked(bool)`.
4. **Timeout coordination**:
   - Wrap `timeoutState` usage inside CardStore (`getTimeoutName()`, etc.).

> _Status (2025-11-21)_: `buttonTrial`, `buttonList`, `displayFeedback`, `recording`, `recordingLocked`, `submmissionLock`, `pausedLocks`, `inFeedback`, `displayReady`, `inputReady`, `feedbackUnset`, `wasReportedForRemoval`, `numVisibleCards`, `trialStartTimestamp`, `trialEndTimeStamp`, `CurTimeoutId`, `CurIntervalId`, `buttonEntriesTemp`, `dialogueHistory`, `dialogueTotalTime`, `currentDisplay`, `currentAnswer`, `userAnswer`, `videoSource`, and `currentScore` now route through `CardStore`. Dialogue UX state (`dialogueDisplay`, `dialogueLoopStage`, `ReviewStudyCountdown`, `dialogueStart`, `dialogueCacheHint`, show-text flags) and the legacy SR/debug flags (`debugParms`, `sampleRate`, `ignoreOutOfGrammarResponses`, `audioWarmupInProgress`, `ttsRequested`, `ttsWarmedUp`, `srWarmedUp`, `enterKeyLock`, `cardStartTimestamp`, etc.) have been wired through the store as well, so helpers/events no longer touch `Session` or `cardState` directly for those buckets. New in this update: `hiddenItems`, `questionIndex`, and the timeout UI handles live in `CardStore`; `curTdfUISettings` is owned by `UiSettingsStore`; and `currentExperimentState` is mediated by the new `ExperimentStateStore`.

Each sub-step should include:
- Removing `import { ReactiveDict }` usage from the feature file (if moved).
- Adding unit-level comments so future authors know which CardStore API to use.

### Phase 3 â€“ Session Key Hardening
1. Identify keys that should not be mutated outside dedicated controllers (e.g., `Session.set('currentDeliveryParams', ...)`).
2. Build small helper modules (`deliveryParamsStore`, `experimentStateStore`) or extend CardStore to proxy these keys.
3. Update code to call `DeliveryParamsStore.get()` instead of `Session.get(...)` in helpers/events.
4. Add runtime assertions if raw `Session.set` is attempted from disallowed contexts (optional but helpful during migration).

> _Status (complete)_: `DeliveryParamsStore` now wraps `currentDeliveryParams`, and the card template plus supporting modules read/write the object exclusively through the facade alongside the other Session facades.

### Phase 4 â€“ Enforcement & Cleanup
1. Remove direct exports of `cardState` and friends. Only the store module should hold references.
2. Replace remaining `cardState.` occurrences with CardStore accessors (verify via `rg`).
3. Add lint rule or grep-able comment block at the top of `card.js` stating the policy (â€œDo not use `cardState` directly; import CardStore insteadâ€).
4. Update relevant docs (CARD_JS_ARCHITECTURE, README_CARD_REFACTORING) to reflect the new architecture.

> _Update (2025-11-21)_: Complete. `client/views/experiment/modules/cardStore.js` now only exports `CardStore`, and `card.js` declares an inline `no-restricted-imports` rule to block direct `cardState`/`srState`/`trialState`/`timeoutState` imports. `rg "cardState\."`, `rg "srState\."`, `rg "trialState\."`, and `rg "timeoutState\."` all return no matches outside the store module, so lingering direct mutations have been removed ahead of the broader trial-state refactor.

> _Ownership refresh (2025-11-21)_: Maintain the canonical owner list for each high-traffic Session key (DeliveryParamsStore, ExperimentStateStore, UiSettingsStore, CardStore, or legacy holdouts) directly in this plan so new work doesn't regress to raw `Session` mutations.

---

## 5. Testing & Verification
- **Unit/Integration**: For modules with tests, inject a mock CardStore to ensure features read/write via the API.
- **Manual scenarios**:
  1. Load various trial types (study, drill, button, audio) and verify UI reflects CardStore values.
  2. Toggle speech recognition and confirm recording indicators respond to store changes only.
  3. Navigate away mid-trial to ensure `destroy()` clears state (no stale microphone icon, no lingering timeouts).
- **Logging**: Temporarily enable verbose logging in CardStore setters to detect unexpected mutation frequency.

---

## 6. Risks & Mitigations
- **Missed keys**: If a `cardState` entry isnâ€™t migrated, behavior may diverge. Mitigate by running the grep report after each phase.
- **Reactive ripple effects**: Moving data can break autoruns if dependencies arenâ€™t tracked. Ensure CardStore uses `ReactiveVar`/`Tracker.Dependency` for derived selectors where needed.
- **Session coupling**: Some `Session` data is shared outside card.js. Coordinate with owners (e.g., `unitEngine`) before wrapping those keys.

---

## 7. Next Actions
1. Port the Blaze smoke tests (`client/views/experiment/card.test.js`) to consume CardStore APIs instead of mutating `Session` so regressions hit automation.
2. Add focused unit coverage for `client/views/experiment/modules/cardStore.js` (initialization, lifecycle, and a few representative selectors) to guard against accidental API drift.
3. Re-run the Phase 0 scripts whenever new card-scoped state appears to keep the appendices current and help reviewers catch regressions quickly.

With those follow-ups, the codebase remains ready for the trial-state refactor and other elegance improvements.





