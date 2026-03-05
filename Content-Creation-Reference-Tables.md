# Content Creation Reference Tables

**Last Updated:** 2026-03-04 | **For:** Teachers & Content Creators | **Level:** Intermediate to Advanced

This page is the field-level lookup companion to:
- [Content Creation Concepts](Content-Creation-Concepts)
- [Content Creation Cookbook](Content-Creation-Cookbook)
- [Content Creation and Posting (hub)](Content-Creation-and-Posting)

---

## Table of Contents

1. [Overview](#overview)
2. [TDF File Structure](#training-tutor-definition-file-tdf)
   - [Setspec (Lesson Settings)](#setspec)
   - [Units](#unit)
   - [Delivery Parameters](#deliveryparams)
   - [UI Settings](#mofacts-ui-settings)
3. [Related Guides](#see-also)

---

## Overview

This page is a **reference-only** guide for field names and behavior.
For first-lesson walkthroughs and minimal starter examples, use [Quick Start: Content Creation](Quick-Start-Content-Creation).

To set up content for students, yourself, or someone else, you must create **2 files**:

1. **TDF (Training/Tutor Definition File)** - Controls lesson behavior and structure
2. **Stimulus File** - Contains the actual questions and answers

Type/serialization note: many deployments store config values as JSON strings (for example `"true"` and `"30000"`). Follow existing package conventions in your environment.

---

# Training/Tutor Definition File (TDF)

The file has a JSON structure and the required first grouping is `setspec`.

## setspec
All TDFs contain a `setspec` object that applies to all units.

### Canonical `setspec` fields

These names align with `tooltipContent.js` and [Audio & Speech Settings](Audio-and-Speech-Settings).

| Field | Type / Format | Default | Notes |
|---|---|---|---|
| `name` | string | n/a | Short internal identifier. |
| `lessonname` | string | n/a | Full display name. |
| `userselect` | `"true"` \| `"false"` | `"false"` | Show lesson on dashboard when `"true"`. |
| `stimulusfile` | string filename | n/a | Must match uploaded stimulus filename. |
| `lfparameter` | number/string `0..1` | `1` | String-match threshold for open responses. |
| `hintsEnabled` | `"true"` \| `"false"` | `"true"` | Enables upload-time hint generation. |
| `tags` | string array | n/a | Search/filter labels. |
| `experimentTarget` | string path | n/a | Direct experiment path segment. |
| `shuffleclusters` | range string | n/a | Shuffle within ranges (for example `0-3 4-7`). |
| `swapclusters` | range string | n/a | Shuffle order of non-overlapping ranges. |
| `randomizedDelivery` | integer/string | n/a | Number of retention-interval conditions. |
| `prestimulusDisplay` | string | n/a | Intertrial prompt text. |
| `progressReporterParams` | array[6] | `[0.7,30,60,30,90,60]` | Progress-report tuning values. |
| `disableProgressReport` | `"true"` \| `"false"` | `"false"` | Hides progress report when `"true"`. |
| `loadbalancing` | `"min"` \| `"max"` | n/a | Condition assignment strategy. |
| `countcompletion` | `"beginning"` \| `"end"` \| integer/string | n/a | When condition counts increment. |
| `simTimeout` | integer/string (ms) | n/a | Simulation-only timing. |
| `simCorrectProb` | number/string `0..1` | n/a | Simulation-only correctness probability. |

### Audio/Speech fields in `setspec`

Use canonical spellings exactly:
- `speechIgnoreOutOfGrammarResponses` (not `speechIgnoreOutOf GrammarResponses`)
- `enableAudioPromptAndFeedback` (not `enableAudio PromptAndFeedback`)

| Field | Type / Format | Default | Notes |
|---|---|---|---|
| `speechAPIKey` | string | unset | Google Speech key; see [Audio & Speech Settings](Audio-and-Speech-Settings). |
| `textToSpeechAPIKey` | string | unset | Google TTS key. |
| `audioInputEnabled` | `"true"` \| `"false"` | `"false"` | Enables SR availability for lesson. |
| `audioInputSensitivity` | integer/string `0..60` | `20` | Mic threshold. |
| `speechIgnoreOutOfGrammarResponses` | `"true"` \| `"false"` | `"false"` | Ignore transcripts outside answer set. |
| `speechOutOfGrammarFeedback` | string | `"Response not in answer set"` | Message for ignored transcripts. |
| `enableAudioPromptAndFeedback` | `"true"` \| `"false"` | `"false"` | Advertises TTS support in UI. |
| `audioPromptMode` | `"silent"` \| `"question"` \| `"feedback"` \| `"all"` | `"silent"` | Default prompt playback mode. |
| `audioPromptVoice` | string | `"en-US-Standard-A"` | Question voice ID. |
| `audioPromptFeedbackVoice` | string | `"en-US-Standard-A"` | Feedback voice ID. |
| `audioPromptQuestionSpeakingRate` | number/string `0.25..4.0` | `1` | Question speed multiplier. |
| `audioPromptFeedbackSpeakingRate` | number/string `0.25..4.0` | `1` | Feedback speed multiplier. |
| `audioPromptQuestionVolume` | number/string `-6..6` | `0` | Gain (dB) applied to question prompts. |
| `audioPromptFeedbackVolume` | number/string `-6..6` | `0` | Gain (dB) applied to feedback prompts. |
| `audioPromptSpeakingRate` | number/string `0.25..4.0` | `1` | Legacy fallback speaking rate. |

### Media and asset resolution constraints

| Rule | Requirement |
|---|---|
| Canonical media references | Use canonical references generated by upload/conversion flows. |
| Legacy fallback assumptions | Do not rely on non-canonical filename fallback behavior in new content. |
| Package scope | Ensure references resolve within the assigned package/content scope. |
| Runtime behavior on unresolved media | Expect fail-fast behavior rather than silent substitution/skips. |

### Reference `setspec` snippet

This mirrors current package usage (for example `Countries of the World`, `AllConditions_Fixed`) without embedding real keys.

```json
{
  "setspec": {
    "name": "countries_top200",
    "lessonname": "Countries of the World",
    "stimulusfile": "Countries_of_the_World_top200_2025.json",
    "userselect": "true",
    "lfparameter": "0.85",
    "shuffleclusters": "0-199",
    "experimentTarget": "flashcardtest",
    "audioInputEnabled": "true",
    "enableAudioPromptAndFeedback": "true",
    "audioPromptMode": "feedback",
    "speechIgnoreOutOfGrammarResponses": "true",
    "uiSettings": {
      "experimentLoginText": "Turk ID"
    }
  }
}
```

## unit

A TDF is a sequence of "units" following the setspec. Units have the following fields
        
| Fields | Default | Explanation |
|--------|---------|------------|
| unitname | n/a | For tracking of data
| unitinstructions |n/a  | Displayed with continue button
| buttonorder | fixed | Fixed or random order of the buttons for all trials for this unit (avoids hardcoding in stimuli)
| deliveryparams | n/a | Set of values described below related to content delivery
| buttontrial | False | Whether the trials are displayed on the button interface if it is a learning session
| assessmentsession | n/a  | Set of values describing unit if it is a designed pattern of trials (not optimization), this is one of two current fundamental types of units.
| learningsession |n/a  | Set of values describing control by a selection algorithm, the other fundamental type of unit.
| buttonOptions |n/a  | If option for buttontrial is true, this is a comma delimited list of possible options
| instructionminseconds | 0 | This is the minimum time the student may may view the instructions (to better ensure reading)
| instructionmaxseconds | 0 (which implies no maximum) | This is the maximum time the student may may view the instructions (to standardize instruction)
| turkemailsubject | n/a  | Subject heading for the Amazon Turk message that reminds students to come back to practice the subsequent unit later.
| turkemail |n/a  | Contents of email
| turkbonus |n/a  | Amount of the Amazon Turk bonus triggered if unit is reached
| picture |n/a  | image presented with the unit instructions
| countcompletion     | n/a | Sets where the participant count iterates at the unit level. Any unit with this tag will increment the participant count for the root TDF. Requires `setspec.loadbalancing` to be 'min' or 'max and `setspec.countcompletion` is not used.                           |  
   
## deliveryparams
"deliveryparams" is designated within each unit if it gives practices or quiz items of some type.

`deliveryparams` vs `uiSettings`:
- Use `deliveryparams` for trial behavior and timing (what the system does and when).
- Use `uiSettings` for presentation-only controls (how the interface looks/text labels/visibility).
- `deliveryparams` affects learning flow and scoring behavior; `uiSettings` should not change correctness or scheduling.
- Canonical definitions are maintained in [Glossary](Glossary).
        
### Delivery Parameters Table

#### General and Display Settings
|Fields|Default|Explanation|
|---|---|---|
|showhistory|false|Enables scrolling history during practice|
|fontsize|3|CSS font size|
|initialview|0|Allows 2 stimuli parts for an item; the first of which is shown for initialview ms|
|readyPromptString||Display string between trials|
|readyPromptStringDisplayTime||Display time for the ready prompt string in ms|
|forceSpacing| True |Ensures a spacing of 2 in learningsessions, regardless of model, False: allows the unit to gracefully end when there are no available stimuli.|
|resetStudentPerformance | False | The user's displayed progress will be reset, historical data is preserved.|
#### Feedback, Timing, and Scoring
|Fields|Default|Explanation|
|---|---|---|
|forceCorrection|false|Forces the student to type the correct response after feedback|
|scoringEnabled|isLearningSession|Enables or disables scoring in learning session|
|correctprompt|0|Time in ms the system presents the "you got it right" message|
|feedbackType|default| defaults to unelaborated feedback, also refutational and dialog modes if setup with full MoFaCTS|
|purestudy|0|Time in ms the system presents the item when it is a study-only trial|
|drill|0|Time in ms the system waits before timeout, resets for each keypress|
|reviewstudy|0|Time in ms the system presents the item after failure in a drill|
|practiceseconds|0|The duration of practice for a learning session|
|correctscore|1|Amount score increases for correct response|
|incorrectscore|0|Amount score decreases for incorrect response|

#### User Control and Advanced Features
|Fields|Default|Explanation|
|---|---|---|
|skipstudy|false|If true, study trials can be skipped by pressing the spacebar|
|lockoutminutes|0|The number of minutes waited before the system allows the student to proceed|
|falseAnswerLimit|9999999|The number of incorrect responses provided for each button trial|
|allowPhoneticMatching|false|Enables Double Metaphone phonetic matching|
|autostopTimeoutThreshold|0|count the number of timeouts in a row. If we have seen that many (or more) timeouts in a row, then we leave the page.|
|optimalThreshold|none| Overrides any stimulus file optimum values (p.stimParameters[1]) with a probability to be used in learningsession selections|

### Operational validation before assignment

1. Verify lesson appears under intended class-selection context.
2. Verify one launch using a real student account.
3. Verify at least one new export row appears after launch/response.
4. For condition-root content, verify expected condition labels in exported data.

### Deprecated Fields and Migration

| Field | Status | Migration Guidance |
|---|---|---|
| `useSpellingCorrection` | Deprecated | Do not use in new lessons. Use `lfparameter` for tolerance and optionally `allowPhoneticMatching` for pronunciation-style matching. |
| `audioPromptSpeakingRate` | Legacy fallback | Prefer `audioPromptQuestionSpeakingRate` and `audioPromptFeedbackSpeakingRate` for explicit per-channel control. |

# MoFaCTS UI Settings

MoFaCTS reads `uiSettings` from the tutor definition file. Most options can be supplied globally in `setspec.uiSettings` and overridden per unit; the login prompt text is lesson-only and comes strictly from `setspec`.

## Lesson-Level Only (setspec.uiSettings)
| uiSetting Name | Options | Default | Description |
|----------------|---------|---------|-------------|
| `experimentLoginText` | string | "Amazon Turk ID" | Supplies the prompt text shown on the experiment login screen before any units run. Retrieved exclusively from `setspec.uiSettings`. |

## Shared Lesson/Unit Settings
The following settings can be defined in `setspec.uiSettings` for a lesson-wide default or overridden within individual units via `unit.uiSettings`.

### Main Trial Interface (question on screen)
| uiSetting Name | Options | Default | Description |
|----------------|---------|---------|-------------|
| `displayCardTimeoutAsBarOrText` | "both" \| "bar" \| "text" \| "false" | "both" | Controls the countdown shown while the main prompt is visible. |
| `displayTimeOutDuringStudy` | true \| false | true | Shows or hides the main-prompt timer during study trials. |
| `displayPerformanceDuringStudy` | true \| false | false | Toggles live performance indicators during study trials. |
| `displayPerformanceDuringTrial` | true \| false | true | Toggles live performance indicators during drill/test trials. |
| `stimuliPosition` | "top" \| "left" | "top" | Sets the placement of the prompt relative to the response area. |
| `choiceButtonCols` | number | 1 | Sets the number of columns used for multiple-choice options. |
| `showStimuliBox` | true \| false | true | Adds or removes the background frame around the prompt. |
| `stimuliBoxColor` | CSS color \| Bootstrap class | "alert-bg" | Defines the color/class applied to the prompt frame. |
| `inputPlaceholderText` | string | "Type your answer here..." | Sets placeholder text inside open-response inputs. |

### Pre-Trial & Navigation Controls (before advancing)
| uiSetting Name | Options | Default | Description |
|----------------|---------|---------|-------------|
| `displayReadyPromptTimeoutAsBarOrText` | "text" \| "false" | "false" | Shows or hides the ready-prompt countdown text. (Progress bar support removed.) |
| `displayConfirmButton` | true \| false | false | Adds a confirm button that must be enabled before moving past the current prompt. |
| `continueButtonText` | string | "Continue" | Provides the label used on Continue/Confirm buttons. |
| `skipStudyButtonText` | string | "Skip" | Labels the optional Skip Study button when present. |
| `instructionsTitleDisplay` | "headerOnly" \| true \| false | "headerOnly" | Controls the header shown on instruction screens preceding units. |
| `lastVideoModalText` | string | "This is the last video, do not progress unless finished with this lesson." | Overrides the message that appears in the final video modal before returning to prompts. |

### Feedback & Review Interface (after answering)
| uiSetting Name | Options | Default | Description |
|----------------|---------|---------|-------------|
| `displayReviewTimeoutAsBarOrText` | "both" \| "bar" \| "text" \| "false" | "both" | Chooses how the review countdown is shown after incorrect answers. |
| `displayUserAnswerInFeedback` | "onCorrect" \| "onIncorrect" \| true \| false | "onIncorrect" | Appends the learner's submitted response to the feedback label for the specified outcomes. When combined with simple feedback, the learner answer only shows if another element (such as the centered answer panel) is visible. |
| `displayCorrectAnswerInCenter` | true \| false | false | Moves the correct answer into the dedicated panel between the prompt and response area; helpful when the feedback label itself is kept short. |
| `singleLineFeedback` | true \| false | false | Keeps the feedback label on one line by stripping extra line breaks; set to false when the answer should drop beneath the Correct/Incorrect text. |
| `feedbackDisplayPosition` | "top" \| "middle" \| "bottom" | "middle" | Chooses whether the feedback label renders in the top prompt area, the center overlay, or the lower panel, changing where the Correct/Incorrect text (and any appended answer) appears. |
| `onlyShowSimpleFeedback` | "onCorrect" \| "onIncorrect" \| true \| false | "onCorrect" | Replaces the full feedback sentence with a colorized 'Correct.'/'Incorrect.' label for the selected outcomes; combine with the centered answer panel if you still need the answer visible. |
| `suppressFeedbackDisplay` | true \| false | false | Hides the feedback interface entirely, immediately advancing after an answer. |
| `incorrectColor` | HTML color | "darkorange" | Color used for "Incorrect" labels in feedback. |
| `correctColor` | HTML color | "green" | Color used for "Correct" labels in feedback. |

#### Feedback Interactions
- Turning on `onlyShowSimpleFeedback` keeps the top/bottom label concise; enable `displayCorrectAnswerInCenter` if you still want the full answer visible beneath the prompt.
- `singleLineFeedback` = true keeps the label inline, while false adds a break so the answer text can appear on the next line inside the same container.
- `feedbackDisplayPosition` swaps which DOM container receives the label: top (`UserInteraction`), middle (`feedbackOverride` overlay), or bottom (`userLowerInteraction`).
- `displayUserAnswerInFeedback` appends the learner response unless simple feedback replaces the message; pair it with the centered answer panel when you want both.

---

## See Also

- [Content Creation and Posting (hub)](Content-Creation-and-Posting) - Routing page for concepts/reference/recipes
- [Content Creation Concepts](Content-Creation-Concepts) - Definitions and modeling boundaries
- [Content Creation Cookbook](Content-Creation-Cookbook) - Practical recipes and templates
- [Stimulus Files](Stimulus-files-(content)) - Question content and media
- [Trial Types Reference](Trial-Types-Reference) - Understanding d, t, s, m, n, i, f trial types


