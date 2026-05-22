# Data Output and Reports

**Last Updated:** 2026-05-22 | **For:** Teachers, Researchers, Content Owners | **Level:** Advanced

## Overview

The current Svelte-branch data export is a tab-separated values download (`.tsv`), not a CSV workflow.

Where to download:

- Main menu -> Data Download
- admin UI reference: [Admin Reference](Admin-Reference#data-download)

What the current code actually does:

- Only TDFs you own are listed in the Data Download page.
- `Download all data for TDFs you own` exports history for every TDF whose `ownerId` is your user id.
- Per-row downloads are also owner-only. Shared accessors and public visibility do not grant export permission in this flow.
- Class-based export is not available in this flow.
- Rows are sorted by student, then by client `Time`, then by `recordedServerTime`, then by `eventId`.
- Export text is whitespace-normalized and trimmed to DataShop-style length limits before writing the TSV.

## Current Download Behavior

- The page shows one row per owned TDF.
- If a TDF root has `setspec.condition`, the row also shows a sitemap button.
- In the current UI, both the normal row button and the sitemap button call the same `downloadDataByFile` method whenever the TDF has a `content.fileName`.
- That means a normal row download for a root TDF already includes the root plus any condition-child TDFs referenced by `setspec.condition` that are also owned by the same user.
- Referenced condition children that are not owned by the current user are not included.
- If a TDF is missing `content.fileName`, the standard row button falls back to `downloadDataById`, which exports only that TDF id.

## Export Format

- Files download as `.tsv`.
- The header row is generated from `outputFields` in code.
- The exported header repeats the generic labels `Condition Name` and `Condition Type` four times. Internally these map to A-D condition slots.
- No extra dynamic `CF (...)` columns are appended by the current export path.

## Columns Actually Exported

### Identity and condition columns

| Header in TSV | Current behavior |
| --- | --- |
| `Anon Student Id` | Username from the logged-in learner record. |
| `Session Id` | Not a simple integer. Svelte trial/video rows use a string built from trial start time plus current TDF name; instruction rows use the Meteor connection session id. |
| `Condition Name` (1st pair) | Fixed label `tdf file`. |
| `Condition Type` (1st pair) | Current TDF name. |
| `Condition Name` (2nd pair) | Fixed label `xcondition`. |
| `Condition Type` (2nd pair) | `experimentXCond` or blank/null. |
| `Condition Name` (3rd pair) | Fixed label `schedule condition`. |
| `Condition Type` (3rd pair) | Parsed schedule condition for schedule units; `N/A` for video control rows; blank when unavailable. |
| `Condition Name` (4th pair) | Fixed label `how answered`. |
| `Condition Type` (4th pair) | Input source such as `keyboard`, `button`, `timeout`, `SR`, `simulation`, or video action names like `play`, `pause`, `seek`. |

### Unit, response, and feedback columns

| Header in TSV | Current behavior |
| --- | --- |
| `Level (Unit)` | Current unit number. |
| `Level (Unitname)` | Current unit `unitname`. |
| `Level (Unittype)` | Current unit type such as `schedule`, `model`, `video`, `autotutor`, or `Instruction`. |
| `Problem Name` | JSON-stringified value of the original display value used for the prompt. |
| `Step Name` | Same value as `Problem Name` in the current Svelte history logger. |
| `Time` | DataShop transaction timestamp. Answer rows use response-start time; timeout rows use timeout time; study rows use study exposure start; video rows use wall-clock control-action time; instruction rows use continue time. |
| `Problem Start Time` | Trial/problem exposure start for card rows, captured when trial content begins its fade-in. Instruction rows use instruction render time. Video rows use the video-session start timestamp when available. |
| `Selection` | `answer` for normal text/SR answer rows, `multiple choice` for button rows, `video` for video control rows, `autotutor-chat` for AutoTutor rows, and `instruction` for instruction rows. |
| `Action` | `respond` for answer/timeout rows, `study` for study rows, the video control action for video rows, `autotutor-turn` or `autotutor-complete` for AutoTutor rows, and `continue` for instruction rows. |
| `Input` | Learner answer for normal trials; AutoTutor rows store the learner chat message; video rows store the action name here too. |
| `Outcome` | Exported as `STUDY`, `CORRECT`, or `INCORRECT` for standard trial rows. AutoTutor rows export `INCORRECT` for incomplete turns and `CORRECT` for the completion turn. Video and instruction rows leave outcome blank. |
| `Student Response Type` | `HINT_REQUEST` for study rows, `ATTEMPT` otherwise, `N/A` for video control rows. |
| `Student Response Subtype` | Simplified prompt-type code built from the display: combinations of `T`, `I`, `A`, `C`, `V`, or `NA`; `autotutor` for AutoTutor rows. |
| `Tutor Response Type` | `HINT_MSG` for study rows and incomplete AutoTutor turns, `RESULT` otherwise, `N/A` for video control rows. |
| `Tutor Response Subtype` | Always blank in the current export mapper. |
| `Feedback Classification` | Stored `feedbackType` history metadata for standard rows when present; AutoTutor rows store `autotutor` or `correct`; blank for video and instruction rows. |
| `Feedback Text` | Built from the Svelte feedback-text builder for normal trials; for AutoTutor rows it is the tutor chat reply; for video rows it is the current `#UserInteraction` text content. |
| `KC (Default)` | Stored default KC for the current stimulus when present. |
| `KC Category(Default)` | Always blank. |
| `KC (Cluster)` | Cluster KC from the current stimulus cluster, or `N/A` for video control rows. |
| `KC Category(Cluster)` | Always blank. |
| `Event Type` | `instruct` for instruction rows; `autotutor-turn` for AutoTutor rows; blank for standard trial and video rows. |

Older stored trial rows did not have separate `Problem Start Time`, `Selection`, or `Action` fields. The export mapper derives those where possible: `Problem Start Time` falls back to the old stored `time`, `Time` is inferred as `Problem Start Time + CF (Start Latency)` when that latency is available, button rows infer `Selection = multiple choice` from `CF (Button Order)`, study rows infer `Action = study`, and instruction/video rows infer their row descriptors from their stored unit/video fields.

### Custom-field columns

| Header in TSV | Current behavior |
| --- | --- |
| `CF (Audio Input Enabled)` | `true` only when the learner has audio input enabled and the TDF has `audioInputEnabled === 'true'`. |
| `CF (Audio Output Enabled)` | Value from `Session.get('enableAudioPromptAndFeedback')`. |
| `CF (Display Order)` | Current displayed question order; AutoTutor rows use the conversation turn count. |
| `CF (Stim File Index)` | Original cluster index, schedule item cluster index for schedule units, or AutoTutor cluster index. |
| `CF (Set Shuffled Index)` | Shuffled schedule/item index currently in play. |
| `CF (Alternate Display Index)` | Alternate display index when used; otherwise blank/null. |
| `CF (Stimulus Version)` | `whichStim` from the current card info. |
| `CF (Correct Answer)` | First answer token before any `~` split; AutoTutor rows use the authored `idealAnswer`. |
| `CF (Overlearning)` | Always `false` in the current export mapper. |
| `CF (Response Duration)` | Duration from response start to response submit/end. |
| `CF (Start Latency)` | Start latency for drill/test rows; `-1` for study rows; blank/null for video control rows. |
| `CF (End Latency)` | Total trial latency for drill rows; `0` for test rows; `-1` for study rows; blank/null for video control rows. |
| `CF (Feedback Latency)` | Feedback/review timing for standard rows. It starts at feedback/study fade-in start and ends at the pre-fade finalization cutoff used for the export row. It intentionally does not wait for fade-out end, because history/model finalization must complete before fade-out so the next trial can commit immediately with no blank transition gap. For test rows it is `-1`; blank/null for video control rows. |
| `CF (Review Entry)` | Review-entry marker/value passed from the card flow. |
| `CF (Button Order)` | Comma-separated `buttonValue` order for button trials. |
| `CF (Item Removed)` | `true` if the learner reported the item for removal. |
| `CF (Note)` | Optional JSON/text note. AutoTutor rows store a JSON summary of expectation coverage, misconception flags, selected move, progress, cost, model, completion, and stop state. |
| `CF (Entry Point)` | Learner login entry point. |
| `CF (Video TimeStamp)` | Current player time for video control rows. Blank for normal card rows. |
| `CF (Video Seek Start)` | Prior seek start time for video seek rows. |
| `CF (Video Seek End)` | Seek destination time for video seek rows. |
| `CF (Video Current Speed)` | Current playback speed for video control rows. |
| `CF (Video Current Volume)` | Current playback volume for video control rows. |
| `CF (Video Previous Speed)` | Previous playback speed for video control rows. |
| `CF (Video Previous Volume)` | Previous playback volume for video control rows. |
| `CF (Video Is Playing)` | Player `playing` state for video control rows. |

## Important Current Quirks

- The page historically described `Condition Namea/Typea` style headers, but the actual TSV header row collapses those to repeated `Condition Name` / `Condition Type` labels.
- The current export stores section/entry-point information internally as a fifth condition pair, but `Condition Namee` / `Condition Typee` are not included in the exported TSV.
- The current export includes `Level (Unittype)` and `Feedback Classification`, which older docs often omitted.
- Stored standard-trial outcomes may remain lower-case for internal app compatibility, but the TSV export normalizes them to DataShop-style uppercase values.
- `CF (Response Time)` is no longer exported because it was an absolute submit timestamp with a misleading custom-field name. Use `Time`, `Problem Start Time`, and the latency/duration fields instead.

## Fields Documented Elsewhere But Not In The Current TSV

The following items are not part of the current Svelte-branch TSV export and should not be treated as current Data Download columns:

- `CF (GUI Source)`
- `CF (Correct Answer Syllables)`
- `CF (Correct Answer Syllables Count)`
- `CF (Display Syllable Indices)`
- Separate `CF (Review Latency)` column
- `CF_Self_Paced_Pretrial`
- `CF_Self_Paced_Posttrial`

## Code References

Current behavior documented above comes from these code paths:

- Download UI: `C:\dev\MoFaCTS\mofacts\client\views\experimentReporting\dataDownload.html`
- Download UI logic: `C:\dev\MoFaCTS\mofacts\client\views\experimentReporting\dataDownload.ts`
- Download methods: `C:\dev\MoFaCTS\mofacts\server\methods\analyticsMethods.ts`
- Export builder: `C:\dev\MoFaCTS\mofacts\server\experiment_times.ts`
- Export field list: `C:\dev\MoFaCTS\mofacts\common\Definitions.ts`
- Export field mapping: `C:\dev\MoFaCTS\mofacts\server\orm.ts`
- Svelte trial history rows: `C:\dev\MoFaCTS\mofacts\client\views\experiment\svelte\services\historyLogging.ts`
- Video control history rows: `C:\dev\MoFaCTS\mofacts\client\views\experiment\svelte\components\VideoSessionMode.svelte`
