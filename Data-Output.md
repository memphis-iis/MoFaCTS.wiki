# Data Output and Reports

**Last Updated:** 2026-03-20 | **For:** Teachers, Researchers, Content Owners | **Level:** Advanced

## Overview

Use Data Download to export detailed student activity for TDFs you own.

Where to download:

- Main menu -> Data Download
- admin UI reference: [Admin Reference](Admin-Reference#data-download)

Current export behavior is owner-scoped:

- TDF ownership controls who can export
- condition-root exports can include the selected owned root plus owned condition variants tied to that root
- export validation should confirm both row count and expected condition labels

## Default Workflow

1. export the owned lesson you care about
2. confirm the file contains the expected lesson and condition labels
3. spot-check one recent student attempt
4. use the column reference below only after the export itself looks correct

Common questions this page helps answer:

- did the student actually launch the lesson?
- was the answer correct or incorrect?
- how long did the trial take?
- which unit, condition, or input mode produced the row?

### Export screenshot

![Annotated data export workflow](images/workflows/export-data-annotated.svg)

Annotations:
1. Owned TDF selector
2. Export format selector
3. Download button
4. Output preview / downloaded CSV columns

### Notation used in this page

`d(x, y)` means: use value `x` if present; otherwise use fallback `y`.

## DataShop Export Columns

`*` indicates fields that are also emitted for instruction-only rows. Most learning/assessment rows include the full set.

| Column Header | Default / Typical Value | Plain-English Description |
| --- | --- | --- |
| * **Anon Student Id** | student login | User identifier for the row. |
| * **Session ID** | incrementing integer | Which attempt/run of the lesson this row belongs to for that student. |
| * **Condition Namea** | TDF filename | Source lesson package identifier. |
| * **Condition Typea** | `tdf file` | DataShop-required type label for Condition A. |
| * **Condition Nameb** | condition index | Long-term retention/randomized condition assigned to the student. |
| * **Condition Typeb** | `xcondition` | DataShop-required type label for Condition B. |
| **Condition Namec** | schedule condition | Assessment schedule condition. |
| **Condition Typec** | `schedule condition` | DataShop-required type label for Condition C. |
| **Condition Named** | input mode | How the response was entered. |
| **Condition Typed** | `how answered` | DataShop-required type label for Condition D. |
| * **Level (Unit)** | unit index | Unit order within the lesson run. |
| * **Level (Unitname)** | unit name | Human-readable unit label. |
| **Problem Name** | prompt text or filename | Item identifier used for the current prompt. |
| **Step Name** | problem + sequence marker | Step identifier for repeated appearances of the same item. |
| * **Time** | client timestamp | Trial start time captured on the client. |
| **Selection** | empty | DataShop-required reserved field. |
| **Action** | empty | DataShop-required reserved field. |
| **Input** | learner response | Raw answer submitted by the learner. |
| **Outcome** | `CORRECT` / `INCORRECT` | Scoring result for the response. |
| **Student Response Type** | `HINT_REQUEST` or `ATTEMPT` | DataShop response category for learner action. |
| **Student Response Subtype** | qtype | Additional response subtype metadata. |
| **Tutor Response Type** | `HINT_MSG` or `RESULT` | DataShop response category for system output. |
| **Tutor Response Subtype** | empty | DataShop-required reserved field. |
| **KC (Default)** | item KC | Knowledge component label for the exact item. |
| **KC Category (Default)** | empty | DataShop-required reserved field. |
| **KC (Cluster)** | cluster KC | Knowledge component label for the related item group or cluster. |
| **KC Category (Cluster)** | empty | DataShop-required reserved field. |
| **CF (GUI Source)** | input mode | Custom field for UI source/channel metadata. |
| **CF (Audio Input Enabled)** | true/false | Whether speech recognition mode was enabled on this trial. |
| **CF (Audio Output Enabled)** | true/false | Whether text-to-speech/audio output mode was enabled on this trial. |
| **CF (Display Order)** | integer | Position of this trial within the unit run. |
| **CF (Stim File Index)** | integer | Cluster index from the stimulus file. |
| **CF (Set Shuffled Index)** | integer | Post-shuffle cluster index when shuffled ordering is used. |
| **CF (Alternate Display Index)** | integer | Which alternate display variant was used. |
| **CF (Stimulus Version)** | integer | Which stim variant in the cluster was shown. |
| **CF (Correct Answer)** | text | Expected correct response for drill/test rows. |
| **CF (Correct Answer Syllables)** | comma-delimited text | Correct answer segmented into syllables. |
| **CF (Correct Answer Syllables Count)** | integer | Number of syllables in the correct answer. |
| **CF (Display Syllable Indices)** | index list | Syllable positions currently shown as hints. |
| **CF (Overlearning)** | true/false | Indicates overlearning selection state in adaptive modes. |
| **CF (Response Time)** | client timestamp | End-of-response time used for latency calculations. |
| **CF (Start Latency)** | milliseconds | Time from trial start to first learner input. |
| **CF (Response Latency)** | milliseconds | Time from first input to submitted response. |
| * **CF (Review Latency)** | milliseconds | Time spent in review/study/feedback phase. |
| **CF (Review Entry)** | text/flag | Forced-correction or review entry marker/value. |
| **CF (Button Order)** | order string | Button option order shown for button-based trials. |
| **CF (Note)** | text | Error log or runtime note field. |
| * **Feedback Text** | text or asset path | Feedback text or referenced media file shown after response. |

Additional custom timing fields:

- `CF_Self_Paced_Pretrial`: delay between trial load and learner-triggered audio playback
- `CF_Self_Paced_Posttrial`: delay between response and second playback trigger; often `-1` when not applicable

## Condition-Root Export Checks

Use this checklist when exporting reports that span condition-root families:

1. confirm the selected target includes the intended root and condition set
2. confirm the export includes the expected condition labels
3. spot-check at least one known participant per condition branch
4. verify timestamps and response fields for recent activity
5. if expected branches are missing, re-check root-TDF ownership and whether those condition children are also owned under that root
