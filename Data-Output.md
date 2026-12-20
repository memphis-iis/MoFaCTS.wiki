# Data Output and Reports

Use this reference when downloading or interpreting lesson trial records. For class progress and deadlines, use [Instructor Reporting](Class-Setup-and-Assignment-Workflow#instructor-reporting).

## Overview

Open **Data** in the main navigation, or **Detailed Data** from the practice menu, to download tab-separated values (`.tsv`).

![Data Download page](images/screenshots/09-data-download.png)

<a id="current-download-behavior"></a>

### Choose what to download

| Action | Scope |
| --- | --- |
| **Download your history across all TDFs** | History for the signed-in learner. Use an ordinary account session for an account-wide download. The server blocks this action inside a study-bound session. |
| **Download all data for TDFs you own** | History for lessons whose owner is the signed-in account. |
| Download icon next to a lesson | History for the selected owned TDF. The row's canonical ID selects the lesson. |
| Family icon next to a condition root | History for the owned root and its condition TDFs. Each child must still have the same owner and match the root's ordered filename and ID lists. An invalid family stops the download. |

Owned lesson downloads include both real and simulated histories. Filter `CF (Mock User)` to **0** for human learners or **1** for simulated learners. Personal history downloads and learner dashboards exclude simulated activity. For simulation accuracy, keep `CF (SPARC Attempt) = 1` and count `CORRECT` and `INCORRECT` in `Outcome`. A blank simulated typed answer can be an incorrect attempt. Use `Anon Student Id` to group participants and `KC (Cluster)` for the saved learning target of the answered question.

Only owned lessons appear in the list. Teacher or administrator status, shared lesson access, and public visibility do not confer lesson export access. Use [Instructor Reporting](Class-Setup-and-Assignment-Workflow#instructor-reporting) for section progress. The Data Download page has no class export.

Both download types use a single-use link that expires after five minutes. Keep the link private. Request a new one after expiry, cancellation, or an ownership or scope change. The server rechecks scope before serving an owned download. It prepares and sorts owned rows in bounded batches before streaming the TSV. Personal-history downloads stream the learner's rows directly. Cancelling a personal download closes the cursor.

### Row order

Owned downloads group by internal student identity and sort by transaction time, then server recording time and numeric event ID where available. Personal downloads sort by stored `recordedServerTime`, `time`, and `eventId`. Use the exported time fields and event types to verify adjacency when reconstructing trials.

The owned download sorts records in private temporary files. It closes the cursor and cleans up its sort files on completion, cancellation, or a handled error. Startup also checks for marked sort directories left by a stopped process. Allow disk space for large exports and include that temporary storage in the [data lifecycle plan](Data-Privacy-IRB-FERPA-Notes#what-data-mofacts-handles).

A course can assign a root lesson that delivers a condition-specific child. History retains the delivered lesson and the assignment context. Keep the root-to-condition mapping with the study records. The ordinary TSV identifies the delivered TDF by name and has no separate columns for the root or assignment ID.

## Export Format

- The header row is generated from `outputFields` in code.
- The exported header repeats the generic labels `Condition Name` and `Condition Type` four times. Internally these map to A-D condition slots.
- Both scopes use the same columns and UTF-16 little-endian encoding. The formatter collapses whitespace and limits text to 255 UTF-16 code units in ordinary fields, 65,535 in Feedback Text and KC fields, and 65,000 in other CF fields. Bounded JSON in `CF (Simulation Activity)` is preserved directly. A malformed row can be skipped with a server diagnostic.

## Exported columns

### Identity and condition columns

| Header in TSV | Current behavior |
| --- | --- |
| `Anon Student Id` | Opaque Prolific participation key, a study-scoped key when another experiment root can be resolved, or the recorded identifier for ordinary practice. Ordinary records with only an internal user ID resolve the account username in a bounded export batch. Recorded labels remain unchanged, and study-only account usernames are never exposed by this resolution. Stored histories are not rewritten. |
| `Session Id` | For current Svelte card trials, a learning-attempt ID combines the attempt's ISO timestamp and TDF ID. Video controls use a UTC date label and TDF name. Instruction rows use the Meteor connection session ID when available. SPARC events may use their own attempt or dialogue ID. Verify boundaries using event type, unit and lesson context before grouping different row types. |
| `Condition Name` (1st pair) | Fixed label `tdf file`. |
| `Condition Type` (1st pair) | Current TDF name. |
| `Condition Name` (2nd pair) | Fixed label `xcondition`. |
| `Condition Type` (2nd pair) | The stored delivery condition. The trial, instruction and video-control writers can leave it blank when the condition is numeric zero. A blank alone cannot distinguish index 0 from an absent label. |
| `Condition Name` (3rd pair) | Fixed label `schedule condition`. |
| `Condition Type` (3rd pair) | Parsed schedule condition for schedule units; `N/A` for video control rows; blank when unavailable. |
| `Condition Name` (4th pair) | Fixed label `how answered`. |
| `Condition Type` (4th pair) | Input source such as `keyboard`, `button`, `timeout`, `SR`, `simulation`, or video action names like `play`, `pause`, `seek`. |

### Unit, response, and feedback columns

This table describes ordinary trial rows. See [SPARC dialogue and learner progress](#sparc-dialogue-and-learner-progress) for SPARC questions.

| Header in TSV | Current behavior |
| --- | --- |
| `Level (Unit)` | Zero-based unit number. Progressive source-card rows record unit `1`, the learning unit in the source lesson. |
| `Level (Unitname)` | The unit's `unitname`. Progressive source-card rows use their source unit name. |
| `Level (Unittype)` | Stored unit type such as `schedule`, `model`, `video`, `sparc`, or `Instruction`. Older standalone AutoTutor records can use `autotutor`. |
| `Problem Name` | JSON-stringified value of the original display value used for the prompt. |
| `Step Name` | Same value as `Problem Name` in the current Svelte history logger. |
| `Time` | **Response-onset / transaction timestamp**, in client-clock Unix milliseconds. On card attempts, the first recorded input timestamp is used; when no input was recorded, submission/timeout time is substituted. A timeout after typing retains the earlier first-input timestamp. Study rows use exposure start; video rows use control-action time; instruction rows use continue time. This is not generally the trial-start timestamp. |
| `Problem Start Time` | **Trial-reveal timestamp**, in client-clock Unix milliseconds. Card rows use the clock reading associated with starting the visible reveal/fade-in; this does not certify completed browser paint, completed audio, or input availability. Instruction rows use instruction render time. Video rows use the video-session start timestamp when available. See the reconstruction rules below for older records. |
| `Selection` | `answer` for normal text/SR answer rows, `multiple choice` for button rows, `video` for video control rows, and `instruction` for instruction rows. |
| `Action` | `respond` for answer/timeout rows, `study` for study rows, the video control action for video rows, and `continue` for instruction rows. |
| `Input` | Learner answer for normal trials; video rows store the action name here too. |
| `Outcome` | Exported as `STUDY`, `CORRECT`, or `INCORRECT` for standard trial rows. Video and instruction rows leave outcome blank. |
| `Student Response Type` | `HINT_REQUEST` for study rows, `ATTEMPT` otherwise, `N/A` for video control rows. |
| `Student Response Subtype` | Simplified prompt-type code built from the display: combinations of `T`, `I`, `A`, `C`, `V`, or `NA`. |
| `Tutor Response Type` | `HINT_MSG` for study rows, `RESULT` otherwise, `N/A` for video control rows. |
| `Tutor Response Subtype` | Always blank in the current export mapper. |
| `Feedback Classification` | Stored `feedbackType` history metadata for standard rows when present; blank for video and instruction rows. |
| `Feedback Text` | Built from the Svelte feedback-text builder for normal trials; for video rows it is the current `#UserInteraction` text content. |
| `KC (Default)` | Stored default KC for the current stimulus when present. |
| `KC Category (Default)` | Blank when no category was recorded. |
| `KC (Cluster)` | Cluster KC from the current stimulus cluster, or `N/A` for video control rows. |
| `KC Category (Cluster)` | Blank when no category was recorded. |
| `CF (History Schema Version)` | Stored history schema version. Older records can be blank. |
| `Event Type` | See the SPARC mapping below. Other units retain their existing event field. |

Older stored trial rows did not have separate `Problem Start Time`, `Selection`, or `Action` fields. The export mapper derives those where possible: `Problem Start Time` falls back to the old stored `time`, `Time` is inferred as `Problem Start Time + CF (Start Latency)` when that latency is available, button rows infer `Selection = multiple choice` from `CF (Button Order)`, study rows infer `Action = study`, and instruction/video rows infer their row descriptors from their stored unit/video fields.

### SPARC dialogue and learner progress

The regular DataShop file contains one row per question attempt. It brings the prompt, instruction, result and feedback together. Decisions, menus, timing intervals and feedback events add no rows. Count scored attempts with `Outcome` equal to `CORRECT` or `INCORRECT`. An unanswered item scored at worksheet close and a simulated blank miss both have an empty `Input` and an `INCORRECT` outcome. An ungraded submission stays in the file with a blank outcome.

| Field | Meaning for SPARC questions |
| --- | --- |
| `Level (Lesson)`, `Level (Unit)` | Lesson and unit. The shared unit name and type columns remain available for other activities. |
| `Problem Name`, `Problem View`, `Step Name` | Library question ID or authored problem identity, encounter number for this participant and problem, and the answer step. Repeated responses to a single display share the view. |
| `CF (Turn Start Time)` | First appearance of the turn heading, including a move menu when offered. |
| `Problem Start Time`, `Time` | Question display and answer submission, respectively. For a worksheet omission, submission is recorded at close. |
| `CF (Start Latency)`, `CF (Response Duration)` | Question display to first edit, then first edit to submission. Single clicks and automatic submissions have zero response duration. |
| `CF (End Latency)` | Question display to submission. Equals Start Latency plus Response Duration when both are observed. |
| `CF (Feedback Start Time)` | Feedback appears. Subtract `Time` to measure the wait for feedback. |
| `CF (Feedback Latency)` | Elapsed time from feedback display to the next turn, menu or completion. Add this duration to `CF (Feedback Start Time)` to recover review end. |
| `Selection`, `Action`, `Input` | Response control, interaction and answer. `Input` holds up to 255 characters. `CF (SPARC Answer)` preserves up to 65,000 with TSV whitespace normalization. |
| `Student Response Type`, `Student Response Subtype`, `Tutor Response Type` | `ATTEMPT`, the response format, and `RESULT` for graded answers. |
| `Event Type` | `assess_instruct` for instructional questions and `assess` for worksheet assessments. |
| `CF (SPARC Policy)`, `CF (SPARC Move)` | Instructional policy and selected move. |
| `CF (SPARC Student Persona)`, `CF (SPARC Teacher Persona)` | Stable profile codes. An explicitly blank profile is `none`. Missing evidence stays empty. |
| `CF (SPARC Instruction Text)`, `CF (SPARC Support Text)`, `CF (SPARC Question Text)` | Text saved for the answered question. `Feedback Text` belongs to that response. |
| `CF (Button Order)`, `CF (Correct Answer)` | Displayed choice labels in order and the saved key. Only the lesson owner's SPARC download includes the key. |
| `CF (SPARC Assistance Logits)`, `CF (SPARC Move Probability)` | Assistance in logits and the agent's recorded probability of selecting this move. |
| `CF (SPARC Estimated KC Before)`, `CF (SPARC Estimated KC After)` | Tutor estimates of unassisted proficiency on a 0 to 1 scale. `CF (Probability Estimate)` includes assistance. |
| `CF (SPARC Gain Logits)` | Change in SPARC’s estimate for the target KC, in logits. A simulated student’s actual gain can differ. |
| `CF (SPARC Mock KC Before)`, `CF (SPARC Mock KC After)`, `CF (SPARC Mock Probability)` | Simulated proficiency before and after the gain and the assisted probability used to draw the answer. These remain blank for humans. |
| `CF (SPARC Assessment)` | Saved assessment JSON with its event ID, target changes and practiced target IDs. Deduplicate practiced target IDs per lesson for items practiced. |
| `CF (SPARC Active Learning Ms)` | Only time attributable to an individual answer belongs here. Page-level intervals remain in history for dashboards. Summing answer rows cannot reproduce total active time. |

SPARC timestamps use the browser clock in Unix milliseconds. Durations are in milliseconds. The chat review interval can include time spent preparing the next turn, so it cannot tell you how long the learner read the feedback. All questions on a worksheet share the worksheet start, first feedback exposure and review completion. Missing measurements stay blank, including in older sessions and unfinished reviews.

For SPARC answers the participant key is pseudonymous. Mock users retain their mock IDs. The [DataShop import specification](https://datashop.dev.datashop.org/help?page=importFormatTd) defines the standard fields.

Covered expectations and active misconceptions are integer threshold counts. Raw coverage credit and misconception strength remain separate continuous scores. Binary accuracy uses only explicit correct/incorrect evaluations, including saved choice evaluations; it is not inferred from rubric coverage. See the [measurement and persistence contract](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/history.md#sparc-measurement-contract).

For a single-click multiple-choice answer, first input and submission can occur together, so `CF (Response Duration)` is legitimately zero. Reading time is in `CF (Start Latency)`; the existing End Latency trial-type adjustments still apply. Do not reinterpret this duration as total trial time.

### SPARC library sources

Filter to `CF (SPARC Attempt) = 1` to analyze the content the learner answered. The nine source columns describe the instruction, question and figure for that answer. The instruction includes its accompanying support. A question can appear without an instruction.

| Component | Source | Library identifier | Cosine similarity |
| --- | --- | --- | --- |
| Instruction | `CF (SPARC Instruction Source)` | `CF (SPARC Instruction Entry ID)` | `CF (SPARC Instruction Similarity)` |
| Question | `CF (SPARC Question Source)` | `CF (SPARC Question Entry ID)` | `CF (SPARC Question Similarity)` |
| Figure | `CF (SPARC Figure Source)` | `CF (SPARC Figure Entry ID)` | `CF (SPARC Figure Similarity)` |

`generated` means SPARC created the component for this turn. `retrieved` means it reused library content. Each ID identifies the item actually used. A newly generated explanation can include a retrieved image. When a saved instruction already includes the figure, its figure source is `retrieved` and only the instruction has a match score. The figure ID is the image asset ID. Video passages leave the figure columns blank.

Similarity is numeric when a separate match was recorded. Generated content, absent components and unavailable evidence leave the corresponding fields blank. A blank score differs from a measured zero. Older records can supply these fields when the saved links are available.

For the full replay of one simulated session, the simulator also offers **Download JSON**. Match trials by `questionId`. Each trial’s `sources` object contains the available `instruction`, `question` and `figure` entries. Each entry gives the `entryId`, the recorded `source` when known and the `similarity` or `null` when no separate score was recorded.

### Custom-field columns

| Header in TSV | Current behavior |
| --- | --- |
| `CF (Audio Input Enabled)` | `true` when the effective speech-recognition availability check succeeds, considering lesson/unit settings, learner settings where applicable, and configured credentials. See [Audio and Speech Settings](Audio-and-Speech-Settings#unit-overrides). |
| `CF (Audio Output Enabled)` | `true` when the effective generated spoken-audio mode is not `silent`. |
| `CF (Display Order)` | Current displayed question order. |
| `CF (Stim File Index)` | Original cluster index, or schedule item cluster index for schedule units. |
| `CF (Set Shuffled Index)` | Shuffled schedule/item index currently in play. |
| `CF (Alternate Display Index)` | Alternate display index when recorded. The current card logger can produce a blank for a zero-valued alternate index. |
| `CF (Stimulus Version)` | `whichStim` from the current card info. |
| `CF (Probability Estimate)` | Stored selection-time estimate when available. The card logger truncates numeric values to five decimal places and can write blank if the resulting value is zero. Video control rows use `N/A`. |
| `CF (Correct Answer)` | First answer token before any `~` split. |
| `CF (Overlearning)` | Recorded overlearning flag when available. Unknown values are blank. |
| `CF (Response Duration)` | **Input-to-submission duration**, in milliseconds: submission/timeout timestamp minus first recorded input timestamp. For typed answers this measures the typing interval, including pauses. No-input attempts substitute submission/timeout for first input and therefore produce zero. It does not include feedback. |
| `CF (Start Latency)` | **Reveal-to-first-input latency**, in milliseconds. For no-input attempts, submission/timeout time is substituted, so this becomes reveal-to-submission/timeout latency. Study rows use `-1`; video control rows leave it blank/null. |
| `CF (End Latency)` | **Reveal-to-submission/timeout latency**, in milliseconds, before trial-type adjustments. Includes the start latency and typing interval; excludes feedback. The current logger exports `0` for internal `t`/`h` trials and `-1` for study trials; these are special values, not measured zero/negative durations. Video control rows leave it blank/null. |
| `CF (Feedback Latency)` | Feedback/review timing for standard rows. It starts at feedback/study fade-in start and ends at the pre-fade finalization cutoff used for the export row. It intentionally does not wait for fade-out end, because history/model finalization must complete before fade-out so the next trial can commit immediately with no blank transition gap. For test rows it is `-1`; blank/null for video control rows. |
| `CF (Review Entry)` | Review-entry marker/value passed from the card flow. |
| `CF (Button Order)` | Comma-separated `buttonValue` order for button trials. |
| `CF (Item Removed)` | `true` if the learner reported the item for removal. |
| `CF (Note)` | Stored `CFNote` when present, including dedicated AutoTutor history payloads; blank when absent. Whitespace normalization and export length limits apply. SPARC dialogue state is retained separately in its canonical history payload, so this column is not a complete SPARC transcript export. |
| `CF (Entry Point)` | Learner login entry point. |
| `CF (Video TimeStamp)` | Current player position in seconds for a video control row. Blank for normal card rows. |
| `CF (Video Seek Start)` | Previous recorded player position in seconds. For a seek, the writer uses the position before the seek. |
| `CF (Video Seek End)` | Current player position in seconds when the prior position is available. Use `Action` to identify an actual seek. |
| `CF (Video Current Speed)` | Playback rate multiplier at the event. |
| `CF (Video Current Volume)` | Player volume at the event, from 0 to 1. |
| `CF (Video Previous Speed)` | Playback rate multiplier from the preceding recorded player state, initialized from the player. |
| `CF (Video Previous Volume)` | Volume from the preceding recorded player state, initialized from the player. |
| `CF (Video Is Playing)` | Player `playing` state for video control rows. |
| `CF (Simulation Activity)` | Lossless JSON for authored simulation activity, including build/attempt identity, values and supporting sequence references; blank for other rows. See [Simulation activity](#simulation-activity-in-ordinary-history). |

### Worksheet history

Each saved selection or answer change creates an answer observation. Closing work records an unanswered question as an incorrect observation with an empty response. The dashboard counts answer observations, so its trial count can exceed the number of questions. The review uses the last saved answer for each question within the attempt.

The TSV includes answer observations only. An unanswered item has an empty `Input` and an `INCORRECT` outcome. New worksheet records preserve the displayed question ID, text and order. A changed answer adds another row with the same `Problem View`. The worksheet's start, review, exposure and completion records remain in the database.

Lifecycle rows carry no answer observation and do not enter dashboard trials or accuracy. Worksheet answer records can supply model practice evidence. The worksheet itself uses a fixed question set and does not update the active adaptive model.

## Interpreting Trial Timing

The descriptive names above explain the existing TSV headers; they do not rename the downloaded columns. Absolute timestamps and elapsed durations are different quantities, although both use milliseconds. The following formulas concern card attempts with ordinary measured latency values. Do not apply them to instruction/video events, study rows, or trial-type sentinel values.

### Event origins and calculated fields

| Internal event time | Origin |
| --- | --- |
| Trial reveal | The UI sends `TRIAL_REVEAL_STARTED` with a client `Date.now()` reading. The state machine stores the first accepted reveal time as `trialStart`. |
| Input enabled | The state machine records `inputEnabled` when it enters the input-accepting state. This is distinct from reveal and is not a separate column in this TSV. |
| First input | The first input/activity event supplies its timestamp, or the action reads the client clock. Click-only submission can supply the first-input timestamp. |
| Submission / timeout | Submission uses the submit event timestamp, or the client clock if absent. Timeout handling reads the client clock when the timeout is handled. The logger has a late trial-end substitution if the expected end timestamp is missing; exports alone do not identify every use of that substitution. |
| Feedback start | The feedback-reveal event supplies its timestamp, or the action reads the client clock. |
| Feedback end | Recorded when the state machine enters history finalization, using the event timestamp when supplied or the client clock. This is the logging cutoff, not necessarily the end of the visible fade-out. |

For ordinary measured card attempts:

```text
Time = Problem Start Time + CF (Start Latency)
submission/timeout timestamp = Problem Start Time + CF (End Latency)
typing interval = CF (End Latency) - CF (Start Latency)
CF (Feedback Latency) = feedback-end timestamp - feedback-start timestamp
```

On a no-input timeout, the first-input timestamp is unavailable. The calculation substitutes the timeout timestamp, making start latency equal end latency and response duration zero. This does not mean a key was pressed at timeout. Equality alone does not establish a timeout: click-only responses and immediate submissions can also have equal start/end latencies. Check the fourth `Condition Type` (`how answered`), `Input`, and `Outcome`; an incorrect answer alone is insufficient.

Internal trial type and unit name are different. A unit called `Posttest` can use drill-style trials and retain measured end/feedback latencies. Do not infer the `t`-trial sentinel rules from the unit's name. Study-only rows are passive exposures and must be excluded from typing-time analyses. Check the collection build before interpreting older exports.

### Export reconstruction

The exporter applies these rules before writing the columns:

- If stored `problemStartTime` exists, export it as `Problem Start Time` and export stored `time` as `Time`.
- Otherwise, export stored `time` as `Problem Start Time`. For a non-study row with a valid nonnegative start latency, construct exported `Time` by adding that latency; study rows retain the exposure timestamp.
- This older-record reconstruction assumes the original stored `time` was trial onset. An exact arithmetic identity in the TSV does not independently verify that assumption or browser display timing.
- The exporter writes headers and values using the same ordered field list. The download's UTF-16 encoding does not change timestamp values.

### Trial duration and consecutive rows

`CF (End Latency) + CF (Feedback Latency)` combines reveal-to-submission time and the recorded feedback interval. It excludes any gap between submission and feedback start, and any presentation time after the feedback logging cutoff. It is therefore not automatically the complete reveal-to-next-reveal interval.

For directly consecutive trials from the same participant and run, compare their `Problem Start Time` values when measuring reveal-to-reveal duration. Subtracting the current end and feedback latencies leaves the unmeasured submission-to-feedback gap plus the remaining transition/intertrial time. Do not bridge session boundaries, omitted study trials, or other intervening events.

Consecutive `Time` values usually compare first inputs, not trial reveals. Consequently:

```text
raw remainder = next Time - current Time - current end latency - current feedback latency
reveal-based remainder = raw remainder + current start latency - next start latency
```

The raw remainder can be negative because the two first-input latencies differ. Treat negative reveal-based remainders as a separate issue requiring investigation of event ordering, field validity, clock behavior, and the collection/export builds. Do not label either remainder as pure intertrial time without accounting for the omitted phases.

### Timer Behavior Depends on the Collection Build

The configured `drill` timeout and the exported reveal-to-timeout latency can start at different events. Preserve the collection build and TDF settings with an analysis.

| Runtime examined | Response-countdown origin | Interpretation |
| --- | --- | --- |
| Current source contract documented in [Runtime Timer Contract](Content-Creation-Reference-Tables#runtime-timer-contract) | Trial reveal, or the latest activity reset | Prompt audio and configured audio delay consume the response window. Active speech playback can defer timeout handling until playback finishes. |
| Audio-gated `cardMachine` collection build, identified by image digest `sha256:fe6382e15572bb0cc3181f9b6518eb02c8f4e4707fdb9b7092478e8d49225255` | Entry into the awaiting-input state after the question-audio gate completes | Exported latency starts at reveal and includes preparation/audio before the full response countdown. A roughly four-second audio file followed by a ten-second countdown can produce a 14-15-second no-input timeout. |

In the inspected older build, `questionAudioGateService` waits for prerecorded audio playback to finish before advancing to the state that invokes `mainCardTimeout`. This is a version-specific explanation, not a universal four-second adjustment to subtract from the data. Audio duration, readiness delays, transitions, input-triggered resets, and browser scheduling can vary. The standard TSV does not separately export all those phase boundaries. Current documentation must not be used to retroactively assign newer timer behavior to older records.

## Export conventions and compatibility

- The TSV uses repeated `Condition Name` / `Condition Type` labels, rather than suffixed `Condition Namea/Typea` names.
- The current export stores section/entry-point information internally as a fifth condition pair, but `Condition Namee` / `Condition Typee` are not included in the exported TSV.
- Use `Level (Unittype)` and `Feedback Classification` to distinguish row behavior.
- Stored standard-trial outcomes may remain lower-case for internal app compatibility, but the TSV export normalizes them to DataShop-style uppercase values.
- `CF (Response Time)` is no longer exported because it was an absolute submit timestamp with a misleading custom-field name. Use `Time`, `Problem Start Time`, and the latency/duration fields instead.

## Fields outside the TSV

The following items are not part of the current TSV export and should not be treated as current Data Download columns:

- `CF (GUI Source)`
- `CF (Correct Answer Syllables)`
- `CF (Correct Answer Syllables Count)`
- `CF (Display Syllable Indices)`
- Separate `CF (Review Latency)` column
- `CF_Self_Paced_Pretrial`
- `CF_Self_Paced_Posttrial`

## Implementation references

Current behavior documented above comes from these code paths:

- Download UI: `mofacts/client/views/experimentReporting/dataDownload.html`
- Download UI logic: `mofacts/client/views/experimentReporting/dataDownload.ts`
- Download methods: `mofacts/server/methods/analyticsDownloadMethods.ts` and `analyticsMethods.ts`
- Export builder: `mofacts/server/lib/historyExport.ts`
- Export field list: `mofacts/common/Definitions.ts`
- Export field mapping: `mofacts/server/orm.ts`
- Svelte trial history rows: `mofacts/client/views/experiment/svelte/services/historyLogging.ts`
- Video control history rows: `mofacts/client/views/experiment/svelte/components/VideoSessionMode.svelte`

## Interpreting retained H5P data

Existing H5P records remain readable and exportable. H5P ran as a trial display in a learning or assessment unit. Interpret its event and scoring metadata against the collection revision and original package. Check the columns actually present in the export. The shared history envelope retains its legacy `h5p` component, and current authoring rejects new H5P content.

## Simulation activity in ordinary history

Ordinary history records the meaningful actions selected by an authored rule. Detailed raw observations use a separate trace. Use the [simulation authoring reference](PhET-Simulation-Pilot#record-selected-activity) to configure event conditions, labels, units, and provenance.

Use normal **Download** for meaningful Selection–Action–Input–Outcome history. The existing columns retain their positions and a bounded, lossless JSON `CF (Simulation Activity)` column carries version, build/attempt/source-event identities, origin, selected values, labels/units, and supporting sequence references. Authored simulation activity and lifecycle rows are exported. Internal simulation state-transition and rule-trace rows remain available for replay and are omitted from ordinary export; other units and existing rows retain their behavior. Raw catalogs and detailed notifications never become thousands of ordinary activity rows. New history effects do not classify answers, award task credit or update KCs; those require separate authored effects.

| Information | Owner |
| --- | --- |
| Build identity, supported descriptive addresses | Hash-verified build catalog referenced by the lesson simulation asset |
| Selected variables, labels/units, event/task conditions, hints and KC effects | Stimulus production rules and simulation configuration |
| Actual initial values, dynamic IDs | Attempt metadata and detailed research trace |
| Start, meaningful changes, unsuccessful checks, hints, completion, interruption and failure | Ordinary canonical history |
| Internal notifications, catalogs and reconstruction state | Separate indexed research collection |

The [packaged catalog](PhET-Simulation-Pilot#author-a-simulation-node) describes which bindings the build supports. Use attempt metadata and the research trace for actual values and runtime object identities.

Lifecycle writes reuse authenticated canonical history ingestion and deterministic retry IDs. Interrupted attempts keep their original times and completed tasks. Treat `last-recorded-state-after-reload` as a reference to prior evidence.

## Trace integrity and research access

Protocol 3 separates reactive instruction from research persistence. Validated ordered batches update SPARC working memory and rules directly. Browser receipt acknowledgments release the child to deliver further events while an independent ordered writer saves research batches. The shared collector remains object-event based, with no model polling. Required bindings and sequence/coverage checks still apply before instructional effects.

The host retains accepted batches in a bounded 32 MiB queue until storage completes. Research failure or overflow stops further dependent instruction and marks the attempt incomplete. Decisions already made keep their attempt/sequence references and are not retroactively erased; their raw evidence can still be pending. Normal departure drains accepted writes before closing; abrupt browser loss can interrupt unsaved research. Restart preserves completed work and marks the previous attempt interrupted. This pilot does not provide a crash-proof offline outbox.

See [simulation package evaluation](PhET-Simulation-Pilot#evaluate-a-simulation-package) for how to check the independent instructional and research-storage paths with synthetic data.

The iframe receives a random attempt identity, protocol/build metadata, and acknowledgments. Authentication and learner identity remain in MoFaCTS. Messages require the exact origin, iframe source window, protocol version, build, and attempt. The child bridge drains up to 4,000 records and 1 MiB of serialized record payload per message. When grouping receipts for research storage, the browser adds another receipt only if the group remains at or below 4,000 records and 1 MiB of serialized input batches. Server validation has its own ceiling of 50,000 records and 8 MiB for a serialized batch. These limits apply at different stages of the trace.

Record notifications schedule a flush in the next event-loop task. Idle streams have no recurring timer. The child retries outstanding delivery every second for up to ten seconds. Browser receipt acknowledges accepted data independently of server persistence. Identical retries reuse the pending work. Conflicting retries, sequence gaps, timeouts, queue overflow, individually oversized records, and unsupported required bindings stop dependent instruction.

`simulation_telemetry` is a server-only collection separate from scored history. It stores authenticated attempts and deduplicated ordered batches. Mongo transactions preserve the attempt cursor and batch atomically. Indexes support exact user/scope interruption and bounded per-attempt export. Reload interrupts the old attempt before enabling the explicit Start button. Host failures mark the attempt `incomplete` and retain a bounded reason such as `host-queue-overflow` or `transport-timeout`; ordinary departure records `interrupted` with `left-node`. Existing histories retain instructional decisions and their `observationEvidence` references.

Raw research has no broad reactive publication or ordinary Download entry. Meaningful authored activities use the [ordinary history export](#simulation-activity-in-ordinary-history). `exportSimulationResearchTrace(attemptId, afterSequence)` requires an administrator and returns attempt metadata, at most four batches, and a `nextSequence` cursor. Start at zero and pass the returned cursor until the batch list is empty. Attempt status and reason must accompany research interpretation. Raw traces must not be interpreted as complete physics replay or automatic correctness observations.

The existing administrator-authorized account deletion removes that user's research attempts and batches through the telemetry owner. Deleting lesson content or assets does not erase research traces.

## Operational history and assessment copies

Operational exports retain saved answers and non-answer events. Historical rows combining `levelUnitType: "model"` with `modelEvidenceSource: "assessment"` are redundant assessment copies and are excluded from ordinary TSV exports, analytics and model hydration. Original `schedule` assessment answers remain usable model evidence without making assessment delivery adaptive. Raw backups retain the historical records. Release operators must complete the [assessment-history audit and cutover checks](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/history.md).

## Prolific participation identity

The [identity columns](#identity-and-condition-columns) describe the export keys. Non-Prolific study keys depend on the canonical root and deployment encryption key. Keep the study's identity mapping and key lifecycle in mind when joining exports from different deployments. The [Prolific researcher panel](Researcher-Guide#prolific-researcher-panel) retains the linkage used for operations.
