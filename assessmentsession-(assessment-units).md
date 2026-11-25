# Assessment Sessions (Assessment Units)

---

## What is an assessment session?

An assessment session delivers a predetermined schedule. Use it for pretests, posttests, quizzes, surveys, or controlled experiments that require specified ordering. The schedule can be randomized according to the authored design. Place a fixed assessment in `tutor.unit`.

An adaptive transition can insert a grouped assessment from a template in a single-TDF lesson. The selected clusters replace the template's `clusterlist`. A selection of clusters `2`, `0`, and `2` produces `2-2 0-0 2-2` before any authored shuffling. Supply enough clusters for the grouped templates and test each branch that inserts the assessment.

Each scheduled trial has an input method and [trial type](Trial-Types-Reference). Those choices determine whether the learner studies an answer, responds with or without feedback, or completes a correction. Naming a unit “Posttest” does not itself suppress feedback.

##  Assessment Session Configuration

Assessment sessions are configured with the `assessmentsession` object in a unit. This object defines how the fixed schedule is generated.

> Prerequisites: understand `clusterlist` ranges in [Stimulus Files](Stimulus-files-(content)) and trial mode/type codes in [Trial Types Reference](Trial-Types-Reference).

A unit can include `unitinstructions` before the fixed schedule. For instructions without assessment questions, use an instruction-only unit with no `assessmentsession` object.

## Resume and Persistence Behavior

Assessment sessions use a fixed schedule, but resume is still history-first.

- The schedule artifact is created once for the unit and remains the source for `clusterIndex`, `whichStim`, and `testType`.
- Resume uses the number of scored, committed assessment attempts to index into the saved schedule. A displayed question without a committed response leaves the count unchanged.
- Study-only entries advance the schedule during uninterrupted practice. The resume count excludes those entries, which can reposition a learner earlier than expected in a mixed study-and-test schedule.
- The count is scoped to the learner, delivered lesson, and unit. It is shared by different assignment contexts for the same lesson and unit. Use dedicated assessment lessons when separate assignment attempts must resume independently.
- Schedule construction rejects overlapping template positions and unassigned positions before practice begins. It does not compact gaps or overwrite an earlier trial. For two blocks of ten words, each word's two template entries use position offsets `0` and `10`; `permutefinalresult: "0-9 10-19"` then shuffles the blocks independently. Two entries with offset `0` would overwrite the same position and are invalid.

### Field reference (`assessmentsession`)

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `conditiontemplatesbygroup` | object | Yes | Core schedule template definition grouped by condition labels. |
| `initialpositions` | string | Yes, here or inside `conditiontemplatesbygroup` | Space-delimited template position labels such as `A_1 B_1`. When both locations supply labels, the top-level list comes first. |
| `randomizegroups` | Boolean or `"true"`/`"false"` | Optional, default false | Shuffles the order in which templates within each group receive clusters. The entries inside a template keep their authored offsets. |
| `clusterlist` | string | Yes | Space-separated inclusive cluster ranges used by this unit (for example `0-6 12-17`). Reversed ranges are invalid. |
| `permutefinalresult` | string | Optional | Shuffles each listed zero-based schedule range independently, for example `"0-3 4-7 8-10"`. |
| `swapfinalresult` | string | Optional | Reorders zero-based schedule ranges as intact blocks after any `permutefinalresult` shuffle. Use non-overlapping ranges within the schedule. |
| `assignrandomclusters` | Boolean or `"true"`/`"false"` | Optional, default false | Shuffles the cluster list before templates receive their clusters. |
| `randomchoices` | string | Required when a template uses `r` | Supplies the possible zero-based stimulus indices. A count such as `"3"` supplies indices 0, 1 and 2. Use an inclusive range such as `"2-4"` for specific indices. Every assigned cluster using `r` needs stimuli at those indices. |

### Field reference (`conditiontemplatesbygroup`)

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `groupnames` | string | Yes | Space-separated single-letter group labels (for example `A B C`). |
| `clustersrepeated` | string | Yes | Space-separated integers, one per group, giving the number of trial entries in each template. |
| `templatesrepeated` | string | Yes | Space-separated positive integers, one per group, giving the number of templates that each receive a cluster. |
| `group` | String for one group, array of strings for multiple groups | Yes | Space-separated [trial entries](Trial-Types-Reference#assessment-schedule-entries). Each group supplies `templatesrepeated × clustersrepeated` entries, ordered template by template. |

For each template, its start is the first position of its label in the combined `initialpositions` list. A trial's final position before shuffling is that start plus its entry's offset. Every position must be assigned once. Each assessment saves its realized schedule for resume.

Use the current field names when updating older content. The schema rejects `randomizeconditionsbygroup` and `grouptemplatenum`.

### Worked interpretation example

This unit uses two clusters, each with at least one stimulus. The two entries in each template place a typed drill in the first block and a typed test in the second.

```json
{
  "unitname": "Two blocks",
  "assessmentsession": {
    "clusterlist": "0-1",
    "initialpositions": "A_1 A_2",
    "conditiontemplatesbygroup": {
      "groupnames": "A",
      "clustersrepeated": "2",
      "templatesrepeated": "2",
      "group": "0,f,d,0 0,f,t,2 0,f,d,0 0,f,t,2"
    }
  }
}
```

`A_1` starts template 1 at position 0 and `A_2` starts template 2 at position 1. The offset of 2 puts the second trial for each cluster at positions 2 and 3. The resulting sequence is cluster 0 drill, cluster 1 drill, cluster 0 test, cluster 1 test. All four trials use stimulus index 0.

### Complete unit example

This unit uses three groups of 39 clusters, delivering one drill trial from each of 117 clusters and then shuffling the final schedule. The repeated zero offsets refer to different template starts; repeated trials within the same template need distinct offsets. Its `Posttest` name does not make these `d` trials feedback-free. Use `t` for a typed test without answer feedback.

<details>
<summary>117-cluster assessment unit JSON</summary>

```json
{
  "unitname": "Posttest",
  "unitinstructions": "<p>Thank you for continuing with the experiment. You have now reached the posttest.<br><br> In the posttest, you will be presented with the 117 Chinese character components. Some of these you may not have seen in session 1 since not all items are introduced for all participants. Your task is to type the corresponding English meaning for each component. The timing and feedback will follow the same format as Part 1.</p>",
  "deliverySettings": {
    "drill": 10000,
    "purestudy": 16000,
    "skipstudy": "false",
    "reviewstudy": 6000,
    "correctprompt": 1000,
    "fontsize": 24
  },
  "assessmentsession": {
    "conditiontemplatesbygroup": {
      "groupnames": "A B C",
      "clustersrepeated": "1 1 1",
      "templatesrepeated": "39 39 39",
      "group": [
        "0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0",
        "0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0",
        "0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0"
      ]
    },
    "initialpositions": "A_1 A_2 A_3 A_4 A_5 A_6 A_7 A_8 A_9 A_10 A_11 A_12 A_13 A_14 A_15 A_16 A_17 A_18 A_19 A_20 A_21 A_22 A_23 A_24 A_25 A_26 A_27 A_28 A_29 A_30 A_31 A_32 A_33 A_34 A_35 A_36 A_37 A_38 A_39 B_1 B_2 B_3 B_4 B_5 B_6 B_7 B_8 B_9 B_10 B_11 B_12 B_13 B_14 B_15 B_16 B_17 B_18 B_19 B_20 B_21 B_22 B_23 B_24 B_25 B_26 B_27 B_28 B_29 B_30 B_31 B_32 B_33 B_34 B_35 B_36 B_37 B_38 B_39 C_1 C_2 C_3 C_4 C_5 C_6 C_7 C_8 C_9 C_10 C_11 C_12 C_13 C_14 C_15 C_16 C_17 C_18 C_19 C_20 C_21 C_22 C_23 C_24 C_25 C_26 C_27 C_28 C_29 C_30 C_31 C_32 C_33 C_34 C_35 C_36 C_37 C_38 C_39",
    "randomizegroups": "false",
    "clusterlist": "0-116",
    "permutefinalresult": "0-116",
    "assignrandomclusters": "false"
  }
}
```

</details>

## See Also

- [Trial Types Reference](Trial-Types-Reference) - Trial codes, input methods, and correction settings
- [Learning Sessions](learningsession-(learning-units)) - Adaptive practice sessions
- [Content Creation Reference Tables](Content-Creation-Reference-Tables) - Delivery settings
- [Stimulus Files](Stimulus-files-(content)) - Question content and media
- [Troubleshooting](Troubleshooting) - Canonical issue triage

## Operational Validation

1. Validate schedule output against expected `initialpositions`.
2. Validate condition labels in Data Output for condition-root deployments.
3. Validate class/assignment context before running high-stakes assessments.


## Answer history and later practice

Each assessment answer is saved once as a `schedule` record with `modelEvidenceSource: assessment`. Adaptive practice and shared-course models can subsequently read that original answer. This does not make assessment delivery adaptive. The existing item, timing, outcome, lesson and course boundaries still apply.

Use the original assessment answer as practice evidence. For earlier datasets, see [Operational history and assessment copies](Data-Output#operational-history-and-assessment-copies).
