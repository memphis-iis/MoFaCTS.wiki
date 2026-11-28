# Content Creation Reference Tables

This page is the field-level lookup companion to [Quick Start: Content Creation](Quick-Start-Content-Creation).

---

## Table of Contents

1. [Overview](#overview)
2. [TDF File Structure](#tutor-definition-file-tdf)
   - [Setspec (Lesson Settings)](#setspec)
   - [Units](#unit)
   - [AutoTutor lesson settings](AutoTutor-Sessions#dialogue-settings)
   - [Delivery Settings](#deliverysettings)
3. [Related Guides](#see-also)

---

## Overview

The TDF defines lesson structure and behavior. Its stimulus file supplies prompts, answers, media, and SPARC documents. This reference explains field meanings and interactions; the [creation workflow](Quick-Start-Content-Creation) provides the complete starter files and upload steps.

Use the field types in the [current TDF schema](https://github.com/memphis-iis/MoFaCTS/blob/main/mofacts/public/tdfSchema.json). Some settings still accept strings such as `"true"`. Use JSON numbers for the delivery timers shown in the current examples.

---

## Tutor Definition File (TDF)

The current TDF authoring structure is rooted at `tutor`. The required lesson metadata lives in `tutor.setspec`; lesson and unit delivery behavior lives in `deliverySettings`.

## setspec
All TDFs contain a `setspec` object that applies to all units.

### Canonical `setspec` fields

Use JSON `true` and `false` for the Boolean lesson controls below. Use the delivery-setting types in the [delivery table](#delivery-settings-table) for settings of the same name in `deliverySettings`.

| Field | Type / Format | Default | Notes |
|---|---|---|---|
| `name` | string | n/a | Short internal identifier. |
| `lessonname` | string | Required | Full lesson name displayed to readers. |
| `userselect` | `"true"` \| `"false"` | `"false"` | Makes a root lesson available to signed-in learners in Practice. For private content and assignments, see [Lesson access and ownership](Quick-Start-Content-Creation#lesson-access-and-ownership). |
| `stimulusfile` | string filename | Required | Match the uploaded stimulus filename. |
| `lfparameter` | number or numeric string in `0..1` | `0` at delivery | Similarity threshold for ordinary open responses. Omission or `0` disables fuzzy and phonetic matching. See [Answer alternatives and displayed feedback](Stimulus-files-(content)#answer-alternatives-and-displayed-feedback). |
| `tags` | string array | n/a | Search/filter labels. |
| `prolificCompletionUrl` | optional HTTPS URL | unset | Prolific first-session completion destination; see [Prolific participation](#prolific-participation). |
| `experimentTarget` | string path segment | unset | Direct [experiment entry](Experiment-Routes#route-behavior-model). For Prolific automatic sign-in, use the study ID. |
| `experimentPasswordRequired` | Boolean or Boolean string | `false` | Shows a password field for [manual experiment entry](Experiment-Routes#manual-participant-entry). Prolific automatic entry requires passwordless entry. |
| `condition` | nonempty array of distinct filenames | unset | Lists the child TDF filenames for a condition root. Omit on a standalone lesson. |
| `conditionTdfIds` | nonempty array of distinct IDs | populated at upload | The uploader resolves these IDs in `condition` order. Whole-package launch depends on that mapping. See [Package identity](Quick-Start-Content-Creation#package-identity-copies-and-updates). |
| `shuffleclusters` | space-separated `start-end` pairs | blank | Shuffles the zero-based, inclusive positions within each listed range. |
| `swapclusters` | space-separated `start-end` pairs | blank | Shuffles the order of non-overlapping, zero-based inclusive ranges as blocks. |
| `randomizedDelivery` | array with a positive integer or integer string first | unset | Set on the root. Assigns and saves a delivery index from `0` to the count minus one. Only the first entry supplies the count. The delivery index and TDF condition are selected separately. |
| `prestimulusDisplay` | string | blank | Text shown before the card when `deliverySettings.prestimulusdisplaytime` enables that stage. |
| `showPageNumbers` | Boolean | `false` | Shows page numbers in the ordinary lesson header where it is present. |
| `tips` | string array | unset | Content shown in the lesson tips area. |
| `disableProgressReport` | Boolean or Boolean string | `false` | Hides the lesson progress report when enabled. |
| `allowRevisitUnit` | Boolean | `false` | Allows [returning to the preceding unit](#revisiting-a-unit) from an instruction screen. |
| `recordInstructions` | Boolean or zero-based integer array | `true` | Controls [instruction-view logging](#recording-instruction-views) with the unit setting. |
| `duedate` | string | unset | Supplies a date to Instructor Reporting when a lesson assignment has no `dueAt`. Set class deadlines in [the assignment workflow](Class-Setup-and-Assignment-Workflow#3-assign-the-package-to-the-course). |
| `loadbalancing` | `"min"` \| `"max"` \| `"not-max"` | n/a | Assigns a new participant to an experiment condition from the root TDF's condition counts. See [Condition load balancing](#condition-load-balancing). |
| `countcompletion` | `"beginning"` \| `"end"` \| integer | unset | The [condition-count milestone](#condition-load-balancing). Use these values for new packages. |

The schema still declares `hintsEnabled`, `progressReporterParams`, `simTimeout`, and `simCorrectProb`. The current learner and upload paths have no consumer for those fields. For SPARC hints or model progress, use the [TutorScript effects and progress references](TutorScript-Syntax-Reference#effects-and-document-growth). For simulation behavior use the [PhET authoring contract](PhET-Simulation-Pilot#author-a-simulation-node).

### Cluster order and saved work

Keep all shuffle and swap ranges within the active stimulus file. Use non-overlapping ranges within each setting. The mapping first shuffles positions within the configured groups, then rearranges the configured swap blocks. MoFaCTS saves the resulting mapping and reuses it when the learner returns. If a lesson with saved work has a missing or invalid mapping, it stops with an error. Test the published package order before learners begin and keep question references stable during delivery.

### Condition load balancing

Use `loadbalancing` on a root TDF that lists experiment conditions. It applies when MoFaCTS assigns a condition to a participant who does not already have one. A returning participant keeps their saved condition. When `loadbalancing` is omitted, the initial selection is uniform across the listed conditions.

For a balanced study the root TDF stores one count per condition. `"beginning"` counts initial assignment. `"end"` counts the normal unit-completion transition out of the last unit. An integer counts a normal unit-completion transition into that zero-based unit index, so `1` counts entry into the second unit. A Continue action on an instruction-only unit advances through a separate path without the increment. When the root milestone is omitted, `countcompletion: true` on a unit requests a count at its normal completion. Use [study exports](Data-Output#identity-and-condition-columns) for participant-level analysis. The counters serve allocation and later milestones can increment again if the relevant transition is repeated.

- `"min"` selects randomly among the condition or conditions with the **lowest** count. This is the usual choice when you want the most direct balancing. For counts `[3, 4, 4]`, it always assigns the next participant to the condition with count `3`.
- `"max"` selects randomly among every condition whose count is **below the current highest** count. It deliberately excludes the condition or conditions tied for the highest count; it does *not* select the most-filled condition. For counts `[3, 4, 5]`, it selects randomly between the conditions with counts `3` and `4`, never the one with `5`.

When every condition has the same count, both modes select randomly from all conditions. `"max"` can make several lower-count conditions eligible at once, while `"min"` limits selection to the least-filled condition or tied least-filled conditions.

`"not-max"` adds a server-owned block allocator with the same eligibility rule as `"max"`: conditions below the highest count, or all conditions on an all-equal tie. One shuffled block contains each eligible condition once. The server consumes that block in order, replenishes it after exhaustion, and rebuilds it if the observed maximum count or eligible IDs change. Reordering condition filenames alone does not reset a block; canonical child IDs own its identity.

Block position and participant assignment are saved together in a Mongo transaction. Concurrent launches cannot consume the same slot, and a retry or return uses the participant's saved assignment. For `countcompletion: "beginning"`, the count increment is part of that same transaction. Explicit owner-selected previews do not consume block slots or beginning counts.

The owner or an administrator can use **Reset conditions** on the root row in **Content**. This immediately sets the condition counts to zero and clears the current allocation block. Existing participant assignments stay in place. Record the current counts and reason first if allocation state is part of your study record.

The block is server-owned allocation state and is not authored TDF content.

### Audio/Speech fields in `setspec`

[Audio and Speech Settings](Audio-and-Speech-Settings) is the reference for recognition, voices, rates, volume, language, API credentials and unit overrides. Use [speech-recognition fields](Audio-and-Speech-Settings#speech-recognition-microphone-input) and [text-to-speech fields](Audio-and-Speech-Settings#text-to-speech--audio-prompts) when editing this configuration. Field names are case-sensitive, including `speechIgnoreOutOfGrammarResponses`.

### Media and asset resolution constraints

Media references and asset scope are defined in [Stimulus files](Stimulus-files-(content)#media-reference-rules). Use that same reference for lesson and condition packages.

### Reference TDF snippet

This example shows lesson metadata and delivery defaults. The empty unit array is a placeholder; add runnable units before uploading it as a lesson.

```json
{
  "tutor": {
    "setspec": {
      "name": "countries_top200",
      "lessonname": "Countries of the World",
      "stimulusfile": "Countries_of_the_World_top200_2025.json",
      "userselect": "true",
      "lfparameter": "0.85",
      "shuffleclusters": "0-199",
      "experimentTarget": "flashcardtest",
      "audioInputEnabled": "true",
      "audioPromptMode": "feedback",
      "speechIgnoreOutOfGrammarResponses": "true"
    },
    "deliverySettings": {
      "experimentLoginText": "Participant ID"
    },
    "unit": []
  }
}
```

### Prolific participation

Use the Prolific study ID as `setspec.experimentTarget` and set root `setspec.prolificCompletionUrl` to `https://app.prolific.com/submissions/complete?cc=ABC123` with the study's completion code. The completion code must be nonempty and alphanumeric. No credentials, custom ports, fragments, other hosts, or extra query parameters are accepted; there is no default.

```text
https://your-mofacts-host/experiment/<STUDY_ID>?PROLIFIC_PID={{%PROLIFIC_PID%}}&STUDY_ID={{%STUDY_ID%}}&SESSION_ID={{%SESSION_ID%}}
```

Replace `<STUDY_ID>` with the actual study ID and keep all three placeholders unchanged. Configure passwordless entry for this launch. [Experiment Routes](Experiment-Routes#prolific-entry-and-return-visits) explains identity validation and resumption; the [Prolific researcher panel](Researcher-Guide#prolific-researcher-panel) covers connecting an account, linking a study, first-session completion, return visits, and payment operations.

## unit

A TDF is a sequence of "units" following the setspec. Units have the following fields
        
| Fields | Default | Explanation |
|--------|---------|------------|
| unitname | n/a | For tracking of data
| unitinstructions |n/a  | Displayed with continue button
| buttonorder | fixed | Fixed or random order of the buttons for all trials for this unit (avoids hardcoding in stimuli)
| deliverySettings | n/a | Unified timing, feedback, answer-control, and presentation settings for lesson delivery
| `buttontrial` | `"false"` | Requests buttons for a unit's card trials. The [choice configuration](Stimulus-files-(content)#multiple-choice) explains item-level distractors and how they affect the interface. |
| assessmentsession | n/a  | Set of values describing a fixed schedule/pattern of trials for an assessment unit.
| learningsession |n/a  | Set of values describing adaptive selection by a learning model for a learning unit.
| `sparcsession` | n/a | SPARC lesson configuration. See [AutoTutor lesson settings](AutoTutor-Sessions#dialogue-settings) for display and target fields, and the [SPARC instructional-cycle specification](SPARC-Instructional-Cycle-Specification) for the full behavior. |
| videosession | n/a | Video playback and optional checkpoint questions. See [Video Session Settings](videosession-(video-units-and-adaptive-logic)#video-session-settings) for all fields, defaults, restrictions, replay behavior, and implementation gaps. |
| `buttonOptions` | unset | Comma-separated choices for button trials in the unit. This list supplies the complete choices, including each intended correct answer. See [Multiple Choice](Stimulus-files-(content)#multiple-choice) for per-stimulus choices and the choice-cap limitation. |
| `instructionminseconds`, `instructionmaxseconds` | `0` each | Nonnegative integer seconds on the separate instructions screen. A positive minimum disables Continue while the time gate is active. A positive maximum requests automatic advance after it passes. If both are positive, set the maximum above the minimum. A unit lockout takes precedence. The inline video overlay does not use these fields. |
| `deliverySettings.continueButtonText` | `"Continue"` | Use the [delivery field](#prompt-display-and-feedback-presentation) to label the control. A top-level unit `continueButtonText` is declared in the registry but the current instructions and learner surfaces read the effective delivery setting. |
| turkemailsubject | ignored | Any JSON value is accepted and preserved; hidden in the editor and has no effect.
| turkemail | ignored | Any JSON value is accepted and preserved; hidden in the editor and has no effect.
| turkbonus | ignored | Any JSON value is accepted and preserved; hidden in the editor and has no effect.
| picture |n/a  | image presented with the unit instructions
| `countcompletion` | unset | Set `true` for an eligible unit-level [condition-count milestone](#condition-load-balancing). |
| `recordInstructions` | `true` | Boolean used with lesson [instruction-view logging](#recording-instruction-views). |

Session selectors include `learningsession`, `assessmentsession`, `videosession`, and `sparcsession`. The [gaze prototype](Gaze-Tracking-Prototype) uses `gazecalibrationsession` and the [skeleton demonstration](Skeleton-Demo) uses `skeletondemosession`. A unit with instruction fields such as `unitinstructions` or `picture` and no session object is an instruction-only unit. The [SPARC page reference](Stimulus-files-(content)#sparc-pages) explains page selection and document placement.
   
### Instruction unit examples

An instruction-only unit displays its instructions before advancing.

```json
{
  "unitname": "Welcome",
  "unitinstructions": "<p>Welcome. Click Continue when ready.</p>"
}
```

Use this form when the unit is only an instruction screen. To show instructions before practice or video playback, put the same `unitinstructions` field on a learning, assessment, or video unit.

For instructions followed by practice, put the instructions and learning session on the same unit.

```json
{
  "unitname": "Practice",
  "unitinstructions": "<p>Answer each prompt. The system may repeat difficult items.</p>",
  "learningsession": {
    "clusterlist": "0-9",
    "unitMode": "distance"
  },
  "deliverySettings": {
    "drill": 30000,
    "correctprompt": 1000
  }
}
```

The same `unitinstructions` pattern can be used on `assessmentsession` and `videosession` units.

### Recording instruction views

Advancing from instructions records an `instruct` history row by default. It saves the event when lesson logging is enabled globally, the zero-based unit index is in the lesson list, or unit logging is enabled. To disable logging for a unit, set that unit's `recordInstructions` to JSON `false` and disable lesson-wide logging or omit that index from its list. To log only selected instruction screens, supply integer indices at `tutor.setspec.recordInstructions` and set each unit's Boolean to `false`. An omitted unit setting still enables its log. See [Event origins and calculated fields](Data-Output#event-origins-and-calculated-fields) for the recorded timing.

The separate instructions page waits for the history write before continuing. The inline video instruction overlay requests the same logging after playback starts. A video can play even if that write fails.

### Revisiting a unit

Authorize stepping back with `tutor.setspec.allowRevisitUnit: true` or `deliverySettings.allowRevisitUnit: "true"`. A positive setting at either scope enables the control when there is a preceding unit. Stepping back opens that unit's instructions, resets its current question schedule and video checkpoint cursor, and retains existing history. Test the effect before enabling it in a timed study.

### SPARC turn orientation

<a id="starting-knowledge-component"></a>
<a id="generated-text-reading-level"></a>
<a id="teacher-persona"></a>

Use [AutoTutor lesson settings](AutoTutor-Sessions#dialogue-settings) for turn orientation, starting knowledge component, generated text reading level, and teacher persona.

## deliverySettings

`deliverySettings` controls learner-runtime timing, feedback, answer controls, and presentation.

Supported scopes:

| Scope | Use |
|---|---|
| `tutor.deliverySettings` | Lesson-wide defaults for delivery timing, feedback, prompt presentation, and experiment-login prompt text. |
| `tutor.unit[].deliverySettings` | Unit-level overrides. A unit may also use an array of delivery settings for condition-specific delivery. |
| `tutor.setspec.unitTemplate[].deliverySettings` | Defaults for reusable adaptive/video unit templates. |

At runtime, settings resolve from runtime defaults to the active TDF's lesson-wide object to its selected unit's settings. For a condition family, the active TDF is the selected child. A unit settings array selects a zero-based entry using the active `xcond` index. When the root configures `randomizedDelivery`, the learner's saved or newly assigned index controls selection. Otherwise the optional experiment route segment supplies the index. A missing or out-of-range index uses the first entry. Omitted fields inherit. An explicit zero, false value, or empty string overrides the enclosing value where the field accepts it. Ordinary learners may have [personal settings](Student-Overview#personal-practice-timing) applied to their copy of the active lesson.

Keep `setspec` for lesson metadata, audio API keys, language/voice settings, and non-delivery lesson setup. Use `deliverySettings` for timing, feedback, answer controls, and learner-facing presentation controls.

Language metadata in `setspec` describes authored content. `contentLanguage` is its BCP 47 tag. It supplies language and text-direction attributes and accompanies SPARC generation requests. `recommendedUiLocales` lists suggested platform locales, and `translationStatus` records the author's status (`author-provided`, `not-translated`, `draft`, or `reviewed`). These metadata fields do not translate authored text. For speech languages, see [Audio and Speech Settings](Audio-and-Speech-Settings#language-ownership).
        
### Delivery Settings Table

#### Timing, Scheduling, and Answer Controls

Author the switches `forceCorrection`, `forceSpacing`, `skipstudy`, `checkOtherAnswers`, `allowPhoneticMatching`, `branchingEnabled`, `resetStudentPerformance`, and `allowRevisitUnit` as `"true"` or `"false"` strings. Delivery normalizes these values to Booleans. The presentation switches below use JSON Booleans.

|Fields|Default|Explanation|
|---|---|---|
| `forceCorrection` | `false` | Requires the correct response after incorrect drill feedback. See [Correction settings](Trial-Types-Reference#correction-settings) for the positive feedback-duration prerequisite. |
| `forceSpacing` | `false` | Spaces repetitions of introduced clusters. See [selection eligibility](Learning-Algorithms-Reference#distance-mode-primary-learning-session-mode). |
| `optimalThreshold` | `0.8` | Target recall probability. See [adaptive selection](Learning-Algorithms-Reference#2-selection-policy) for the effective range and the distance selector's 0.5 limitation. |
| `studyFirst` | `0` | Probability from `0` to `1` that the first presentation of an unintroduced learning cluster is a study trial. |
| `purestudy` | `0` | Study-only trial interval in ms. Set a positive duration to allow time to read the displayed answer. |
| `drill` | `0` | Configured response-countdown duration in ms; `0` means no timeout in the current runtime. This is not necessarily the exported reveal-to-timeout latency; see the runtime/version notes below. |
| `practicetimer` | blank | Clock for a learning unit's `practiceseconds` check. Blank uses elapsed time since the current learning engine was created. `"clock-based"` uses accumulated practice time from the performance state. |
| `practiceseconds` | `0` | Complete the learning unit when its clock exceeds this many seconds at a completion check. The value applies when both display timers are zero. [Ending a learning unit](learningsession-(learning-units)#ending-the-unit) |
| `displayMinSeconds` | `0` | Minimum elapsed unit seconds before the timed footer's Continue is enabled. [Video-specific timing](videosession-(video-units-and-adaptive-logic)#shared-unit-and-delivery-settings) |
| `displayMaxSeconds` | `0` | Maximum elapsed unit seconds before automatic advance. `0` disables automatic advance. [Video-specific timing](videosession-(video-units-and-adaptive-logic)#shared-unit-and-delivery-settings) |
| `reviewstudy` | `0` | Incorrect-review duration in ms. |
| `correctprompt` | `0` | Correct-feedback duration in ms. |
| `skipstudy` | `false` | Allows study trials to be skipped from the learner interface. |
| `lockoutminutes` | `0` | Nonnegative integer minutes to wait on the affected unit's instructions before entering that unit. Set `0` for no wait. [Waiting periods and return visits](Experiment-Routes#waiting-periods-and-return-visits) |
| `readyPromptStringDisplayTime` | `0` | Ready-prompt phase duration in ms. |
| `forceCorrectPrompt` | blank | Message shown during force-correction after an incorrect answer. |
| `forcecorrecttimeout` | `0` | Timing field for the older timed correction stage. See [Correction settings](Trial-Types-Reference#correction-settings) for its current delivery limitation. |
| `falseAnswerLimit` | unset | Caps the number of displayed distractors on a button trial. Use a positive integer to prune choices randomly. `0` leaves choices unpruned. See the [unit choice-list limitation](Stimulus-files-(content)#multiple-choice). |
| `checkOtherAnswers` | `false` | Prevents edit-distance matching from accepting a near-match that exactly matches another current answer. |
| `allowPhoneticMatching` | `false` | Enables Double Metaphone phonetic matching after exact and edit-distance matching. Requires a positive `setspec.lfparameter`. |
| `branchingEnabled` | `false` | Enables [branched answer definitions](Stimulus-files-(content)#answer-alternatives-and-displayed-feedback). |
| `resetStudentPerformance` | `false` | Resets displayed progress for the unit while preserving historical data. |
| `allowRevisitUnit` | `false` | Enables the [previous-unit control](#revisiting-a-unit) when applicable. |

#### Runtime Timer Contract

The following describes the current source contract. Delivery timers are measured as the learner-visible presentation envelope, not just the static fully visible period.

- `drill`, `purestudy`, `reviewstudy`, and `correctprompt` begin when the trial content starts its fade-in.
- Fade-in and fade-out time are included in the configured duration.
- Pre-recorded question audio and `timeuntilaudio` count against the configured response window; authors should choose `drill` values that leave enough response time when media is present.
- Generated TTS may extend an expired response/study/feedback timer only until active playback completes. It does not restart a fresh full-duration timer.
- Typed input activity, voice start, and speech-recognition retry/error activity reset the response timeout for drill/test-style response windows.

Use [Interpreting trial timing](Data-Output#interpreting-trial-timing) for exported timestamps and durations, including [older collection builds](Data-Output#timer-behavior-depends-on-the-collection-build) that started the countdown after question audio.

#### Prompt Display and Feedback Presentation
|Fields|Default|Explanation|
|---|---|---|
| `fontsize` | `24` | Numeric pixel size for stimulus display. |
| `stimuliPosition` | `"top"` | Prompt position: `"top"` or `"left"`. |
| `correctLabelText` | `"Correct."` | Leading label for correct-answer feedback. |
| `incorrectLabelText` | `"Incorrect."` | Leading label for incorrect-answer and timeout feedback. |
| `correctColor` | `var(--feedback-correct-color)` | CSS color for correct-answer feedback. |
| `incorrectColor` | `var(--feedback-error-color)` | CSS color for incorrect-answer feedback. |
| `displayUserAnswerInFeedback` | `"onIncorrect"` | Shows the learner answer in feedback: `"onIncorrect"`, `"onCorrect"`, `true`, or `false`. |
| `feedbackLayout` | `"stacked"` | Feedback arrangement: `"stacked"` or `"inline"`. |
| `displayCorrectAnswerInIncorrectFeedback` | `true` | Includes the expected answer in incorrect-answer feedback when available. |
| `displayPerformance` | `false` | Shows the performance/status block. |
| `displayTimeoutBar` | `false` | Shows timeout progress as a visual bar. |
| `displayTimeoutCountdown` | `false` | Shows timeout text/countdown. |
| `choiceButtonCols` | `1` | Number of columns in the card choice grid, from `1` to `4`. |
| `inputPlaceholderText` | `"Type your answer here..."` | Placeholder text for typed-answer inputs. |
| `continueButtonText` | `"Continue"` | Text shown on Continue controls. |
| `skipStudyButtonText` | `"Skip"` | Text shown on the Skip Study button. |
| `caseSensitive` | `false` | Compares typed answers with case preserved. |
| `accentSensitive` | `false` | When enabled, preserves accents in ordinary typed-answer matching. Enable when accent differences matter to the lesson; the default removes combining marks in the normalizer's supported range. |
| `displayQuestionNumber` | `false` | Shows the current question number. |
| `experimentLoginText` | blank | Overrides the label and hint for the study ID input in the [Experiment Portal](Experiment-Routes#manual-participant-entry). Set it on the root in `tutor.deliverySettings`. |

#### Audio-Related Delivery Settings
|Fields|Default|Explanation|
|---|---|---|
| `autostopTranscriptionAttemptLimit` | `3` | Maximum speech-recognition requests per card. Supply a non-negative integer. A value of `0` uses `3` at runtime. |
| `timeuntilaudio` | `0` | Delay in ms before question audio or prompt TTS. |
| `prestimulusdisplaytime` | `0` | Prestimulus display duration in ms. |
| `studyOnlyFields` | blank | Comma-delimited display fields used on study-only trials. |
| `drillFields` | blank | Comma-delimited display fields used on drill/test trials and review feedback. |

### Common Starting Recipes

These are fragments to merge into the corresponding `tutor` or unit object of a complete TDF.

#### Spelling-Tolerant Lesson

```json
{
"setspec": {
  "lfparameter": "0.85"
},
"deliverySettings": {
  "allowPhoneticMatching": "true"
}
}
```

#### Timed Quiz

```json
{
"deliverySettings": {
  "drill": 15000,
  "reviewstudy": 3000,
  "correctprompt": 500
}
}
```

#### Self-Paced Study

```json
{
"deliverySettings": {
  "drill": 0,
  "skipstudy": "true",
  "correctprompt": 1000
}
}
```

### Operational validation before assignment

Follow [Test the lesson](Quick-Start-Content-Creation#step-5-test-the-lesson) before use. For classroom delivery, also [verify the student view](Class-Setup-and-Assignment-Workflow#4-verify-the-student-view). For experiments, check the selected condition and its exported label.

### Deprecated Fields and Migration

| Field | Status | Migration Guidance |
|---|---|---|
| `useSpellingCorrection` | Deprecated | Do not use in new lessons. Use `lfparameter` for tolerance and optionally `allowPhoneticMatching` for pronunciation-style matching. |
| `audioPromptSpeakingRate` | Legacy shared value | Use the [question and feedback speaking rates](Audio-and-Speech-Settings#text-to-speech--audio-prompts). |
| `deliveryparams` / `uiSettings` | Legacy input names | Do not use in new authoring. Use `deliverySettings` at the supported scopes above. |
| `correctscore`, `incorrectscore`, `scoringEnabled`, `onlyShowSimpleFeedback` | Removed | Do not use in new lessons. |
| `singleLineFeedback` | Renamed | Use `feedbackLayout`: `"inline"` for the old true behavior, `"stacked"` otherwise. |
| `forcecorrectprompt` | Renamed | Use `forceCorrectPrompt`. |

---

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Stimulus Files](Stimulus-files-(content))
- [Trial Types Reference](Trial-Types-Reference)
- [AutoTutor Sessions](AutoTutor-Sessions)
