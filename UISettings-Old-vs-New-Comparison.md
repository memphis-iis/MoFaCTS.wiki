# UISettings: card_old vs New Svelte Components — Full Comparison

**Status:** Reference
**Last Reviewed:** 2026-02-15
**Source:** `svelte-app/docs/UISETTINGS_OLD_VS_NEW_COMPARISON.md`

> Generated 2025-02-12. Source files:
> - **card_old**: `client/views/experiment/card_old.js` + `card_old.html`
> - **Svelte**: `client/views/experiment/svelte/components/*.svelte` + `machine/constants.js`

---

## Table of Contents

1. [Quick Summary](#1-quick-summary)
2. [Field-by-Field Comparison (card_old defaults → new Svelte)](#2-field-by-field-comparison)
3. [Settings NOT Implemented in Svelte](#3-settings-not-implemented-in-svelte)
4. [Settings in Svelte That Are NEW (no card_old equivalent)](#4-settings-in-svelte-that-are-new)
5. [Implementation Differences (same field, different behavior)](#5-implementation-differences)
6. [Component Mapping: Where Each Setting Is Consumed](#6-component-mapping)
7. [Priority TODO List](#7-priority-todo-list)

---

## 1. Quick Summary

| Metric | Count |
|---|---|
| Total card_old default fields | 22 |
| Total Svelte DEFAULT_UI_SETTINGS fields | 25 |
| ✅ Fully implemented & matching | See Section 2 row statuses |
| 🔧 Implemented but needs fix | 0 (items in Section 5 are resolved) |
| 🚫 Not wanted in Svelte (will remove) | 18 |
| 🆕 New Svelte-only settings | 3 |
| N/A Legacy card_old only | 3 |

---

## 2. Field-by-Field Comparison

### Legend

| Icon | Meaning |
|---|---|
| ✅ | Fully implemented in Svelte components |
| 🚫 | Not wanted in Svelte — intentionally will not be implemented |
| ⚠️ | Exists in defaults/validator but NOT wired to any `.svelte` component |
| ❌ | Missing from Svelte entirely |
| 🔧 | Implemented but behavior differs from card_old |
| 🆕 | New in Svelte, no card_old equivalent |

### 2A. Layout & Display

| Done | Field | card_old Default | Svelte Default | Status | Notes |
|---|---|---|---|---|---|
| ✓ | `stimuliPosition` | `"top"` | `"top"` | ✅ | CardScreen → `layoutMode` prop to TrialContent. Both support `"top"` / `"left"`. |
| ✓ | `isVideoSession` | _(not in defaults; set via Session)_ | `false` | ✅ | CardScreen checks `uiSettings.isVideoSession` to toggle VideoSessionMode. |
| ✓ | `videoUrl` | _(not in defaults; set via Session)_ | `""` | ✅ | Passed to VideoSessionMode. |
| ✓ | `fadeInDuration` | _(not in defaults; hardcoded)_ | _(removed)_ | 🚫 | **Removed.** CSS handles fade timing via `--transition-smooth`. |
| ✓ | `fadeOutDuration` | _(not in defaults; hardcoded)_ | _(removed)_ | 🚫 | **Removed.** CSS handles fade timing via `--transition-fast`. |
| ✓ | `showStimuliBox` | `true` | _(removed)_ | 🚫 | **Removed.** Stimulus box is always shown; moved to DEPRECATED_FIELDS. |
| ✓ | `stimuliBoxColor` | `"alert-bg"` | _(removed)_ | 🚫 | **Removed.** Theme system handles colors; moved to DEPRECATED_FIELDS. |

### 2B. Feedback Settings

| Done | Field | card_old Default | Svelte Default | Status | Notes |
|---|---|---|---|---|---|
| ✓ | `displayFeedback` | _(no explicit default)_ | _(removed)_ | 🚫 | **Removed.** Feedback gating now uses timeout values (`correctprompt` / `reviewstudy` / `feedbackTimeout`); set to `0` to skip feedback state. |
| ✓ | `displayCorrectFeedback` | _(no explicit default)_ | `true` | ✅ | Passed to FeedbackDisplay.svelte `displayCorrectFeedback`. |
| ✓ | `displayIncorrectFeedback` | _(no explicit default)_ | `true` | ✅ | Passed to FeedbackDisplay.svelte `displayIncorrectFeedback`. |
| ✓ | `correctMessage` | _(implicit: "Correct.")_ | `"Correct."` | ✅ | Passed to FeedbackDisplay + feedbackTextBuilder. |
| ✓ | `incorrectMessage` | _(implicit: "Incorrect.")_ | `"Incorrect."` | ✅ | Passed to FeedbackDisplay + feedbackTextBuilder. |
| ✓ | `correctColor` | `"#00cc00"` | `"var(--success-color)"` | ✅ | **Fixed.** CardScreen now passes `uiSettings.correctColor` / `uiSettings.incorrectColor` to TrialContent. TDF overrides respected. |
| ✓ | `incorrectColor` | `"#ff0000"` | `"var(--alert-color)"` | ✅ | **Fixed.** See correctColor above. |
| ✓ | `displayUserAnswerInFeedback` | `"onIncorrect"` | `"onIncorrect"` | ✅ | Passed to FeedbackDisplay + feedbackTextBuilder `shouldShow()`. |
| ✓ | `displayUserAnswerInCorrectFeedback` | _(derived)_ | `false` | ✅ | Derived in validator from `displayUserAnswerInFeedback`. Passed to FeedbackDisplay. |
| ✓ | `displayUserAnswerInIncorrectFeedback` | _(derived)_ | `true` | ✅ | Derived in validator. Passed to FeedbackDisplay. |
| ✓ | `singleLineFeedback` | `false` | `false` | ✅ | Passed to FeedbackDisplay → feedbackTextBuilder uses `singleLine`. |
| ✓ | `onlyShowSimpleFeedback` | `"onCorrect"` | `"onCorrect"` | ✅ | Passed to FeedbackDisplay → feedbackTextBuilder `shouldShow()`. |
| ✓ | `simplefeedbackOnCorrect` | _(derived)_ | _(removed)_ | 🚫 | **Removed.** Redundant — `onlyShowSimpleFeedback` used directly. Backward compat in validator derives from deprecated split fields. |
| ✓ | `simplefeedbackOnIncorrect` | _(derived)_ | _(removed)_ | 🚫 | **Removed.** Same — redundant derived field. |
| ✓ | `displayCorrectAnswerInCenter` | `false` | _(removed)_ | 🚫 | **Removed.** Legacy card_old feature. Also cleaned from feedbackTextBuilder.js. |
| ✓ | `suppressFeedbackDisplay` | `"false"` | _(removed)_ | 🚫 | **Removed.** Same effect achieved by setting feedback timeouts to 0ms. Also cleaned from feedbackTextBuilder.js. |

### 2C. Performance & Timeouts

| Done | Field | card_old Default | Svelte Default | Status | Notes |
|---|---|---|---|---|---|
| ✓ | `displayPerformanceDuringStudy` | `false` | → merged into `displayPerformance` | ✅ | **Done.** Replaced both card_old settings with single `displayPerformance: true`. PerformanceArea wrapped in `{#if uiSettings.displayPerformance}`. |
| ✓ | `displayPerformanceDuringTrial` | `true` | → merged into `displayPerformance` | ✅ | See above — merged into single `displayPerformance`. |
| ✓ | `displayProgressBar` | _(not in card_old defaults)_ | `true` | 🆕✅ | Svelte-only. Passed to PerformanceArea `showProgressBar`. |
| ✓ | `displayTimeoutBar` | _(not in card_old defaults)_ | `false` | ✅ | **Fixed.** CardScreen now passes `showTimeoutBar={uiSettings.displayTimeoutBar}` directly. |
| ✓ | `displayCardTimeoutAsBarOrText` | `"false"` | _(removed)_ | 🚫 | **Removed.** Bar/text complexity removed. Svelte uses `displayTimeoutBar` (simple boolean). CardScreen logic cleaned. |
| ✓ | `displayReviewTimeoutAsBarOrText` | `"false"` | _(removed)_ | 🚫 | **Removed.** Same — replaced by `displayTimeoutBar`. |
| ✓ | `displayReadyPromptTimeoutAsBarOrText` | `"false"` | _(removed)_ | 🚫 | **Removed.** Same — replaced by `displayTimeoutBar`. |
| ✓ | `displayTimeOutDuringStudy` | `true` | _(removed)_ | 🚫 | **Removed.** Timeout behavior controlled by the timeout value itself (0 = no timeout). |
| ✓ | `timeoutThreshold` | _(not in card_old)_ | _(removed)_ | 🚫 | **Removed.** Dead default. guards.js now uses `THRESHOLDS.CONSECUTIVE_TIMEOUT_WARNING` directly. |


### 2D. Multiple Choice Settings

| Done | Field | card_old Default | Svelte Default | Status | Notes |
|---|---|---|---|---|---|
| ✓ | `choiceButtonCols` | `1` | `1` | ✅ | **Fixed.** Default changed from `2` → `1` to match card_old. |
| ✓ | `displayMultipleChoiceButtons` | _(not in card_old defaults)_ | _(removed)_ | 🚫 | **Removed.** MC buttons appear automatically from stim data (`buttonTrial`). CardScreen now passes `showButtons={true}`. |
| ✓ | `displayConfirmButton` | `false` | `false` | ✅ | Both. card_old: template `{{#if UIsettings.displayConfirmButton}}` + JS click handler. Svelte: CardScreen passes to TrialContent → ResponseArea confirm flow. |

### 2E. Text Input Settings

| Done | Field | card_old Default | Svelte Default | Status | Notes |
|---|---|---|---|---|---|
| ✓ | `inputPlaceholderText` | `"Type your answer here..."` | `"Type your answer here..."` | ✅ | **Fixed.** Default changed to match card_old. |
| ✓ | `displaySubmitButton` | _(not in card_old defaults)_ | `false` | ✅ | Svelte: Passed to TrialContent → ResponseArea → TextInput `showSubmitButton`. card_old uses Enter key only (no explicit submit button setting). |
| ✓ | `displayTextInput` | _(not in card_old defaults)_ | _(removed)_ | 🚫 | **Removed.** Text input visibility determined by `inputMode`. |
| ✓ | `continueButtonText` | `"Continue"` | `"Continue"` | ✅ | card_old: `{{UIsettings.continueButtonText}}` in template. Svelte: CardScreen uses `uiSettings.continueButtonText` for video end overlay. |
| ✓ | `skipStudyButtonText` | `"Skip"` | `"Skip"` | ✅ | **Implemented.** Added `SKIP_STUDY` XState event, handler in study state, `isStudyState` reactive, skip button in CardScreen with styles. |

### 2F. Instructions Settings (card_old only)

| Done | Field | card_old Default | Svelte Default | Status | Notes |
|---|---|---|---|---|---|
| ✓ | `instructionsTitleDisplay` | `"headerOnly"` | _(deprecated)_ | N/A | **card_old:** Derives `displayInstructionsTitle` + `displayUnitNameInInstructions`. **Svelte:** Listed as deprecated in validator. Instructions handled outside card components. |
| ✓ | `lastVideoModalText` | `"This is the last video..."` | _(deprecated)_ | N/A | **card_old:** Used in `#lastUnitModalText`. **Svelte:** Deprecated, not needed. |
| ✓ | `experimentLoginText` | _(not in defaults, runtime)_ | _(deprecated)_ | N/A | **card_old:** Helper `experimentLoginText`. **Svelte:** Deprecated, handled at login level. |

### 2G. Audio & SR Settings

| Done | Field | card_old Default | Svelte Default | Status | Notes |
|---|---|---|---|---|---|
| ✓ | `enableAudio` | _(not in card_old defaults)_ | _(removed)_ | 🚫 | **Removed.** Runtime no longer reads `uiSettings.enableAudio`; audio behavior uses `deliveryParams.ttsEnabled` + user/session toggles. |
| ✓ | `enableSpeechRecognition` | _(not in card_old defaults)_ | _(removed)_ | 🚫 | **Removed.** SR controlled by TDF `setspec` + user toggle. |

### 2H. Miscellaneous

| Done | Field | card_old Default | Svelte Default | Status | Notes |
|---|---|---|---|---|---|
| ✓ | `caseSensitive` | _(not in card_old defaults)_ | `false` | ✅ | Svelte: Passed from `evaluateAnswerService` into `Answers.answerIsCorrect(..., { caseSensitive })`, and honored inside `answerAssess.js` matching. |
| ✓ | `displayQuestionNumber` | _(not in card_old)_ | `false` | 🆕✅ | Svelte-only. CardScreen passes `uiSettings.displayQuestionNumber` → TrialContent → StimulusDisplay `showQuestionNumber`. |

---

## 3. Settings Not Wanted in Svelte (🚫 Intentionally Excluded)

These settings will be **removed** from Svelte `DEFAULT_UI_SETTINGS` and `uiSettingsValidator.js`. They are legacy card_old features, redundant derived fields, or unnecessary complexity.

| Done | Field | Reason for Exclusion |
|---|---|---|
| ✓ | `showStimuliBox` | Removed from defaults. Moved to DEPRECATED_FIELDS in validator. |
| ✓ | `stimuliBoxColor` | Removed from defaults. Moved to DEPRECATED_FIELDS in validator. |
| ✓ | `displayFeedback` | Removed from defaults. Feedback display is controlled by timeout values (`correctprompt` / `reviewstudy` / `feedbackTimeout`); use `0` to disable feedback state. |
| ✓ | `simplefeedbackOnCorrect` | Removed from defaults. `onlyShowSimpleFeedback` used directly. Backward compat in validator. |
| ✓ | `simplefeedbackOnIncorrect` | Removed from defaults. Same as above. |
| ✓ | `displayCorrectAnswerInCenter` | Removed from defaults + feedbackTextBuilder.js. |
| ✓ | `suppressFeedbackDisplay` | Removed from defaults + feedbackTextBuilder.js. Use 0ms feedback timeout instead. |
| ✓ | `displayCardTimeoutAsBarOrText` | Removed from defaults. CardScreen now uses `displayTimeoutBar` directly. |
| ✓ | `displayReviewTimeoutAsBarOrText` | Removed from defaults. Same as above. |
| ✓ | `displayReadyPromptTimeoutAsBarOrText` | Removed from defaults. Same as above. |
| ✓ | `displayTimeOutDuringStudy` | Removed from defaults. Timeout controlled by value itself. |
| ✓ | `displayTextInput` | Removed from defaults. Input visibility determined by `inputMode`. |
| ✓ | `enableAudio` | Removed from defaults. Runtime no longer reads this UI setting; audio behavior is controlled by `deliveryParams.ttsEnabled` + user/session toggles. |
| ✓ | `enableSpeechRecognition` | Removed from defaults. SR controlled by TDF `setspec` + user toggle. |
| ✓ | `fadeInDuration` | Removed from defaults. CSS handles fade timing. |
| ✓ | `fadeOutDuration` | Removed from defaults. CSS handles fade timing. |
| ✓ | `displayMultipleChoiceButtons` | Removed from defaults. MC determined by stim data (`buttonTrial`). |
| ✓ | `timeoutThreshold` | Removed from defaults. guards.js uses `THRESHOLDS.CONSECUTIVE_TIMEOUT_WARNING` directly. |

---

## 4. Settings in Svelte That Are NEW (no card_old equivalent)

| Field | Svelte Default | Component | Notes |
|---|---|---|---|
| `displayProgressBar` | `true` | PerformanceArea | Replaces `displayPerformanceDuring*` |
| `displayTimeoutBar` | `false` | PerformanceArea | New consolidated toggle |
| ~~`displayMultipleChoiceButtons`~~ | ~~`true`~~ | ~~TrialContent/MultipleChoice~~ | 🚫 Removed — MC determined by stim data |
| `displayQuestionNumber` | `false` | StimulusDisplay | Shows "Question N" |
| ~~`timeoutThreshold`~~ | ~~`3`~~ | ~~_(machine only)_~~ | 🚫 Removed — dead default, nothing uses it |

---

## 5. Implementation Differences (same field, different behavior)

All previously identified differences in this section have been resolved in the current code:

- `correctColor` / `incorrectColor`: CardScreen now passes `uiSettings.correctColor` / `uiSettings.incorrectColor`.
- `choiceButtonCols`: Svelte default is now `1` (matches card_old).
- `inputPlaceholderText`: Svelte default now matches card_old.
- `displayPerformance`: consolidated into `displayPerformance` and wired in CardScreen.
- `skipStudyButtonText`: skip button exists in study state with `SKIP_STUDY` event handling.
- `displayFeedback`: removed as a UI setting; feedback flow is controlled by timeout values (`0` disables feedback state).
- `caseSensitive`: honored via `Answers.answerIsCorrect(..., { caseSensitive })` in the active Svelte evaluation path.

---

## 6. Component Mapping

### Where Each Setting Is Actually Consumed in Svelte

| Setting | CardScreen.svelte | TrialContent | FeedbackDisplay | ResponseArea | MultipleChoice | TextInput | PerformanceArea | VideoSessionMode | StimulusDisplay | Machine |
|---|---|---|---|---|---|---|---|---|---|---|
| `stimuliPosition` | → `layoutMode` | `layoutMode` | | | | | | | | |
| `isVideoSession` | ✅ toggle | | | | | | | | | |
| `videoUrl` | | | | | | | | ✅ | | |
| `displayFeedback` | | | | | | | | | | |
| `displayCorrectFeedback` | | | ✅ | | | | | | | |
| `displayIncorrectFeedback` | | | ✅ | | | | | | | |
| `correctMessage` | | ✅ pass | ✅ | | | | | | | |
| `incorrectMessage` | | ✅ pass | ✅ | | | | | | | |
| `correctColor` | ✅ pass from `uiSettings` | ✅ pass | ✅ | | | | | | | |
| `incorrectColor` | ✅ pass from `uiSettings` | ✅ pass | ✅ | | | | | | | |
| `displayUserAnswerInFeedback` | | ✅ pass | ✅ | | | | | | | |
| `displayUserAnswerInCorrectFeedback` | | ✅ pass | ✅ | | | | | | | |
| `displayUserAnswerInIncorrectFeedback` | | ✅ pass | ✅ | | | | | | | |
| `singleLineFeedback` | | ✅ pass | ✅ | | | | | | | |
| `onlyShowSimpleFeedback` | | ✅ pass | ✅ | | | | | | | |
| `displayCorrectAnswerInCenter` | ❌ N/A — deprecated, will not be used in Svelte | | | | | | | | | |
| `suppressFeedbackDisplay` | | | | | | | | | | validator (deprecated only) |
| `displayProgressBar` | | | | | | | ✅ `showProgressBar` | | | |
| `displayTimeoutBar` | ✅ direct pass | | | | | | ✅ `showTimeoutBar` | | | |
| `displayCardTimeoutAsBarOrText` | 🚫 deprecated | | | | | | | | | |
| `displayReviewTimeoutAsBarOrText` | 🚫 deprecated | | | | | | | | | |
| `displayMultipleChoiceButtons` | 🚫 N/A — removing, MC determined by stim data | | | | | | | | | |
| `choiceButtonCols` | | ✅ `buttonColumns` | | | ✅ `columns` | | | | | |
| `displaySubmitButton` | | ✅ `showSubmitButton` | | ✅ | | ✅ | | | | |
| `inputPlaceholderText` | | ✅ `inputPlaceholder` | | ✅ | | ✅ `placeholder` | | | | |
| `displayConfirmButton` | ✅ logic | ✅ pass | | ✅ `confirmMode` | ✅ | | | | | |
| `continueButtonText` | ✅ video end | | | | | | | | | |
| `skipStudyButtonText` | ✅ skip button label | | | | | | | | | |
| `displayQuestionNumber` | | ✅ `showQuestionNumber` | | | | | | | ✅ | |
| `caseSensitive` | | | | | | | | | | ✅ evaluateAnswerService → answerAssess |
| `showStimuliBox` | | | | | | | | | | |
| `stimuliBoxColor` | | | | | | | | | | |
| `enableAudio` | | | | | | | | | | |
| `enableSpeechRecognition` | | | | | | | | | | |

---

## 7. Priority TODO List

### � Fix — Behavior Corrections

| Done | # | Task | Effort | Details |
|---|---|---|---|---|
| ✓ | 1 | **Fix `correctColor` / `incorrectColor` hardcoding** | Easy | CardScreen.svelte now passes `uiSettings.correctColor` / `uiSettings.incorrectColor` to both TrialContent instances. |
| ✓ | 2 | **Fix `choiceButtonCols` default** from `2` → `1` | Trivial | Changed `DEFAULT_UI_SETTINGS.choiceButtonCols` to `1` in constants.js. |
| ✓ | 3 | **Fix `inputPlaceholderText` default** to `"Type your answer here..."` | Trivial | Changed `DEFAULT_UI_SETTINGS.inputPlaceholderText` in constants.js. |
| ✓ | 4 | **Implement `displayPerformance`** (consolidates study/trial settings) | Easy | Added `displayPerformance: true` to defaults. Both PerformanceArea instances wrapped in `{#if uiSettings.displayPerformance}`. |
| ✓ | 5 | **Wire `skipStudyButtonText`** + add skip study button | Medium | Added `SKIP_STUDY` event to constants, handler in XState study state, `isStudyState` reactive, skip button in CardScreen with styles. |

### 🧹 Cleanup — Remove Unwanted Settings

| Done | # | Task | Effort | Details |
|---|---|---|---|---|
| ✓ | 6 | **Remove 18 🚫 settings from `DEFAULT_UI_SETTINGS`** | Medium | Removed all 18 settings from constants.js. Also cleaned feedbackTextBuilder.js and guards.js references. |
| ✓ | 7 | **Clean up `uiSettingsValidator.js`** | Medium | Removed from VALIDATION_RULES, moved to DEPRECATED_FIELDS, cleaned BOOLEAN_OR_STRING_FIELDS, simplified derivation logic. |
| ✓ | 8 | **Remove `displayCardTimeoutAsBarOrText` / `displayReviewTimeoutAsBarOrText` logic from CardScreen** | Easy | Replaced with simple `$: showTimeoutBar = uiSettings.displayTimeoutBar`. |


