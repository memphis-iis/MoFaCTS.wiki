# Data Output and Reports

**Last Updated:** 2026-03-04 | **For:** Teachers, Researchers, Administrators | **Level:** Advanced

---

## Overview

Use Data Download in the admin interface to export detailed student activity.

**Where to download:** Admin panel -> Data Download (see [Admin Reference](Admin-Reference#data-download)).

Current export behavior includes condition-root scoped exports used by recent reporting updates. In practice:
- owner/class filters still scope who is included,
- condition-root exports can include multiple related condition variants in one operation,
- output validation should confirm both row count and expected condition labels.

### Export screenshot (annotated)

![Annotated data export workflow](images/workflows/export-data-annotated.svg)

Annotations:
1. Scope selector (owner/class filter)
2. Export format selector
3. Download button
4. Output preview / downloaded CSV columns

### Notation used in this page

`d(x, y)` means: use value `x` if present; otherwise use fallback `y`.

---

## DataShop export columns

`*` indicates fields that are also emitted for instruction-only rows. Most learning/assessment rows include the full set.

| Column Header | Default / Typical Value | Plain-English Description |
| --- | --- | --- |
| * **Anon Student Id** | student login | User identifier for the row. |
| * **Session ID** | incrementing integer | Which attempt/run of the lesson this row belongs to for that student. |
| * **Condition Namea** | TDF filename | Source lesson package identifier. |
| * **Condition Typea** | `tdf file` | DataShop-required type label for Condition A. |
| * **Condition Nameb** | condition index | Long-term retention/randomized condition assigned to the student. |
| * **Condition Typeb** | `xcondition` | DataShop-required type label for Condition B. |
| **Condition Namec** | schedule condition | Assessment schedule condition (for example group/template assignment). |
| **Condition Typec** | `schedule condition` | DataShop-required type label for Condition C. |
| **Condition Named** | input mode | How the response was entered (button, keypress, timeout, etc.). |
| **Condition Typed** | `how answered` | DataShop-required type label for Condition D. |
| * **Level (Unit)** | unit index | Unit order within the lesson run. |
| * **Level (Unitname)** | unit name | Human-readable unit label. |
| **Problem Name** | prompt text or filename | Item identifier used for the current prompt. |
| **Step Name** | problem + sequence marker | Step identifier for repeated appearances of the same item. |
| * **Time** | client timestamp | Trial start time captured on the client. |
| **Selection** | empty | DataShop-required field (reserved). |
| **Action** | empty | DataShop-required field (reserved). |
| **Input** | learner response | Raw answer submitted by the learner. |
| **Outcome** | `CORRECT` / `INCORRECT` | Scoring result for the response. |
| **Student Response Type** | `HINT_REQUEST` or `ATTEMPT` | DataShop response category for learner action. |
| **Student Response Subtype** | qtype | Additional response subtype metadata. |
| **Tutor Response Type** | `HINT_MSG` or `RESULT` | DataShop response category for system output. |
| **Tutor Response Subtype** | empty | DataShop-required field (reserved). |
| **KC (Default)** | item KC | Knowledge component label for the exact item. |
| **KC Category (Default)** | empty | DataShop-required field (reserved). |
| **KC (Cluster)** | cluster KC | Knowledge component label for related item group/cluster. |
| **KC Category (Cluster)** | empty | DataShop-required field (reserved). |
| **CF (GUI Source)** | input mode | Custom field for UI source/channel metadata. |
| **CF (Audio Input Enabled)** | true/false | Whether speech recognition mode was enabled on this trial. |
| **CF (Audio Output Enabled)** | true/false | Whether text-to-speech/audio output mode was enabled on this trial. |
| **CF (Display Order)** | integer | Position of this trial within the unit run. |
| **CF (Stim File Index)** | integer | Cluster index from the stimulus file. |
| **CF (Set Shuffled Index)** | integer | Post-shuffle cluster index when shuffled ordering is used. |
| **CF (Alternate Display Index)** | integer | Which alternate display variant was used for this item. |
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
| **CF (Note)** | text | Error log / runtime note field. |
| * **Feedback Text** | text or asset path | Feedback text or referenced media file shown after response. |

Additional custom timing fields:
- `CF_Self_Paced_Pretrial`: delay between trial load and learner-triggered audio playback.
- `CF_Self_Paced_Posttrial`: delay between response and second playback trigger; often `-1` when not applicable.

---

## Condition-Root Export Checks

Use this checklist when exporting reports that span condition-root families.

1. Confirm selected target includes the intended root/condition set.
2. Confirm export includes expected condition labels (not only one subcondition).
3. Spot-check at least one known participant per condition branch.
4. Verify timestamps and response fields for recent activity.
5. If expected branches are missing, re-check assignment scope and TDF ownership context.

---

## See Also

- [Admin Reference](Admin-Reference) - Data download functionality
- [Researcher Guide](Researcher-Guide) - Research data workflow
- [Settings.json Reference](Settings-json-Reference) - Runtime configuration
- [Troubleshooting](Troubleshooting) - Issue triage


