# Video Units and Adaptive Logic

**Last Updated:** 2026-09-15 | **For:** Teachers, researchers, and developers | **Level:** Advanced

## Overview

> Prerequisites: understand [Stimulus Files](Stimulus-files-(content)), [Assessment Sessions](assessmentsession-(assessment-units)), and [Trial Types Reference](Trial-Types-Reference).

MoFaCTS supports embedding YouTube videos (or local video files) as video units, with the ability to pause the video at specific timestamps and ask questions. The **adaptive logic** system allows you to dynamically insert or modify video units based on student performance on previous assessments.

Boolean literals in adaptive conditions are case-insensitive: `TRUE`, `True`, and `true` are equivalent, as are the corresponding forms of `false`. These are rule literals, not TDF settings.

Control conditions must place their videos in `tutor.unit` in playback order. Merely listing videos in `setspec.unitTemplate` does not run them; templates require an `adaptive` directive. Adaptive template insertion still creates the video when no question rules match, so that video plays without questions.

Generated adaptive units and selected questions are saved with progress and restored on resume. Attempts created before this state was saved may need administrator review; the runtime reports missing sequence state rather than skipping to Final. This repair does not reset existing attempts.

This page covers:
- Basic video units (`videosession`)
- Adaptive unit templates (`unitTemplate`)
- Dynamic unit insertion with adaptive logic
- Template vs. modification modes (`t` vs `f`)

---

## Table of Contents

1. [Basic Video Units](#basic-video-units)
2. [Unit Templates](#unit-templates)
3. [Adaptive Logic System](#adaptive-logic-system)
4. [Template Mode (t) vs Modify Mode (f)](#template-mode-t-vs-modify-mode-f)
5. [Adaptive Logic Syntax](#adaptive-logic-syntax)
6. [Complete Examples](#complete-examples)
7. [Advanced Topics](#advanced-topics)

---

## Basic Video Units

A video unit plays a video and may include checkpoint questions. A simple video unit with fixed checkpoint questions pauses at predetermined times, so all students see the same questions.

Video units may also include `unitinstructions`; these display before video playback. If the unit should only show text and continue without video playback, use an instruction-only unit instead of `videosession`.

## Owner Updates and Adaptive Continuation

Structural update warnings belong to authoring: reducing clusters/questions (including a reduction within an existing cluster position), or changing the exact ordered authored `unitname` list, requires owner review. Owners may cancel or proceed after the warning that existing attempts may be disrupted. Runtime insertion of adaptive videos never enters that comparison. See [Updating content](Quick-Start-Content-Creation#updating-content-that-has-existing-attempts) for criteria and limitations.

Lesson launch, refresh and resume reuse the saved `adaptiveUnitSequence`, including generated videos and selected questions, rather than reevaluating an already completed pretest branch. The current authored template or adaptive rules do not replace a frozen sequence. Old stored mapping signatures are unused; a structurally valid saved permutation remains valid after shuffle/swap settings change.

Saved positions are retained after an owner-approved update. If a saved unit/question no longer exists, the mapping is missing or invalid, or the adaptive sequence is absent, malformed or belongs to another lesson, the runtime reports that concrete failure. It does not silently choose another unit, regenerate progressed mappings, reset an attempt or delete history.

## Resume and Persistence Behavior

Video sessions now follow the same history-first rule as other unit types.

- Committed checkpoint-question history is the canonical record of video question progress.
- Resume position is derived from completed checkpoint-question count plus the checkpoint order and times defined in the TDF.
- Video playback resumes from the last committed checkpoint time, with the next unanswered checkpoint derived from history.
- Ordinary checkpoint-question display state is not persisted after each question.
- If a checkpoint question was displayed but not answered before reload, there is no new committed history, so resume returns to that same checkpoint position.

### Example: Static Video Unit

```json
{
  "unitname": "Carbon Cycle Video",
  "unitinstructions": "Watch the video and answer the questions that appear.",
  "videosession": {
    "videosource": "https://www.youtube.com/watch?v=TitrRpMUt0I",
    "questions": [25, 26, 27, 28],
    "questiontimes": [66, 92, 387, 458]
  },
  "deliverySettings": {
    "drill": 2000000,
    "correctprompt": 2000,
    "reviewstudy": 12000
  }
}
```

**How it works:**
- Video plays from YouTube
- At 66 seconds (1:06): Video pauses, shows question from cluster 25
- At 92 seconds (1:32): Shows question from cluster 26
- At 387 seconds (6:27): Shows question from cluster 27
- At 458 seconds (7:38): Shows question from cluster 28
- After all questions, unit completes

### Video Source Options

**YouTube URL:**
```json
"videosource": "https://www.youtube.com/watch?v=TitrRpMUt0I"
```

**Local video file:**
```json
"videosource": "my-video.mp4"
```
(File must be uploaded with the TDF package)

Use canonical asset references for local media and validate runtime resolution before assignment.

### Empty Questions (Continuous Playback)

To show a video without checkpoint questions:
```json
"videosession": {
  "videosource": "https://www.youtube.com/watch?v=TitrRpMUt0I",
  "questions": [],
  "questiontimes": []
}
```

`questions: []` and `questiontimes: []` mean continuous playback with no checkpoint questions. The `videosource` is still required.

---

## Unit Templates

Unit templates are **reusable unit definitions** stored in `setspec.unitTemplate`. They can be dynamically inserted into the learning sequence based on adaptive logic.

### Defining Templates

Templates are defined at the top level of your TDF in `setspec`:

```json
{
  "tutor": {
    "setspec": {
      "lessonname": "Adaptive Video Study",
      "stimulusfile": "questions.json",
      "unitTemplate": [
        {
          "unitname": "Video 1: Producers",
          "unitinstructions": "Watch this video about producers.",
          "videosession": {
            "videosource": "https://www.youtube.com/watch?v=VIDEO1",
            "questions": [],
            "questiontimes": []
          },
          "deliverySettings": { ... }
        },
        {
          "unitname": "Video 2: Consumers",
          "unitinstructions": "Watch this video about consumers.",
          "videosession": {
            "videosource": "https://www.youtube.com/watch?v=VIDEO2",
            "questions": [],
            "questiontimes": []
          },
          "deliverySettings": { ... }
        }
      ]
    },
    "unit": [
      { "unitname": "pretest", ... },
      { "unitname": "Final", "countcompletion": true }
    ]
  }
}
```

**Key points:**
- Templates start with **empty** `questions` and `questiontimes` arrays
- Questions will be added dynamically based on adaptive logic
- Templates are indexed: `unitTemplate[0]`, `unitTemplate[1]`, etc.

---

## Adaptive Logic System

The adaptive logic system allows you to **insert or modify units** after a unit completes, based on student performance.

### Core Concepts

When a unit with an `adaptive` property finishes:
1. System evaluates the student's performance on previous questions
2. Applies conditional logic rules (`adaptiveLogic`)
3. Either:
   - **Creates new units** from templates (mode `t`)
   - **Modifies existing units** (mode `f`)
4. Updates canonical experiment control state for the new unit sequence
5. Moves to the next unit in the sequence

### Required Properties

To enable adaptive logic, a unit needs three properties:

```json
{
  "unitname": "pretest",
  "adaptive": ["2,t", "3,t"],
  "adaptiveUnitTemplate": [0, 1],
  "adaptiveLogic": {
    "2": [ /* rules for position 2 */ ],
    "3": [ /* rules for position 3 */ ]
  }
}
```

#### 1. `adaptive` (array of strings)

Specifies **where** and **how** to insert/modify units.

**Format:** `"position,mode"`
- **position** (number): The final position number in the unit sequence
- **mode** (letter): `t` = template, `f` = modify existing

**Example:**
```json
"adaptive": ["2,t", "3,t"]
```
Means: "After this unit finishes, insert template-based units at positions 2 and 3"

#### 2. `adaptiveUnitTemplate` (array of numbers)

Maps which template to use for each adaptive entry.

**Example:**
```json
"adaptiveUnitTemplate": [0, 1]
```
Means:
- First adaptive entry (`"2,t"`) uses `unitTemplate[0]`
- Second adaptive entry (`"3,t"`) uses `unitTemplate[1]`

#### 3. `adaptiveLogic` (object)

Defines the **conditional rules** for when to add questions during videos.

Rules are parsed as data, not JavaScript. Conditions may contain `C<cluster>S<stimulus>` outcome references, `NOT`, `AND`, `OR`, parentheses, Boolean literals, and explicit numeric comparisons/arithmetic. Actions are typed `C<cluster>S<stimulus>` references with an optional non-negative `AT` time and optional `CHECKPOINT`; no action text is executed. Each rule is limited to 4 KiB, 256 syntax nodes, depth 32, and 256 scheduled actions. Malformed tokens or trailing input fail validation.

**Example:**
```json
"adaptiveLogic": {
  "2": [
    "IF NOT C0S0 THEN C8S0 AT 66",
    "IF NOT C1S0 THEN C9S0 AT 132"
  ],
  "3": [
    "IF NOT C2S0 THEN C10S0 AT 87"
  ]
}
```

Keys (`"2"`, `"3"`) correspond to position numbers in the `adaptive` array.

---

## Template Mode (t) vs Modify Mode (f)

The mode flag determines whether to **create a new unit** or **modify an existing one**.

### Template Mode: `"2,t"`

**Creates a NEW unit from a template and inserts it.**

**Starting state:**
```
unit[0] = pretest
unit[1] = Final
```

**After processing `"2,t"`:**
```
unit[0] = pretest
unit[1] = video (from template[0])  INSERTED
unit[2] = Final
```

**Use case:** When you want to **dynamically add** video units based on performance.

### Modify Mode: `"2,f"`

**Modifies an EXISTING unit that's already in the unit array.**

**Starting state:**
```
unit[0] = pretest
unit[1] = video (with hardcoded questions)
unit[2] = Final
```

**After processing `"2,f"`:**
```
unit[0] = pretest
unit[1] = video (with hardcoded + adaptive questions)  MODIFIED
unit[2] = Final
```

**Use case:** When you have a **pre-existing video unit** with hardcoded questions, and you want to **add MORE questions** based on student performance.

## Operational Validation

1. Verify at least one complete video run with pause/question checkpoints.
2. Verify no blank-screen transitions after feedback.
3. Verify inserted/modified adaptive units appear at expected sequence positions.

### Comparison Example

**Control Condition (Static):**
```json
{
  "unit": [
    { "unitname": "pretest", ... },
    {
      "unitname": "video",
      "videosession": {
        "videosource": "...",
        "questions": [25, 26, 27],      // Everyone sees these
        "questiontimes": [66, 92, 387]
      }
    },
    { "unitname": "Final", ... }
  ]
}
```

**Experimental Condition (Adaptive with Templates):**
```json
{
  "setspec": {
    "unitTemplate": [
      {
        "unitname": "video",
        "videosession": {
          "videosource": "...",
          "questions": [],               // Start empty
          "questiontimes": []
        }
      }
    ]
  },
  "unit": [
    {
      "unitname": "pretest",
      "adaptive": ["2,t"],               // Insert template
      "adaptiveUnitTemplate": [0],
      "adaptiveLogic": {
        "2": [
          "IF NOT C0S0 THEN C25S0 AT 66",
          "IF NOT C1S0 THEN C26S0 AT 92"
        ]
      }
    },
    { "unitname": "Final", ... }
  ]
}
```

---

## Adaptive Logic Syntax

Adaptive logic rules determine **which questions to insert** and **when**.

### Rule Format

```
IF <condition> THEN <action> AT <timestamp>
```

**Components:**
- **IF**: Keyword starting the condition
- **condition**: Boolean expression testing student performance
- **THEN**: Keyword separating condition from action
- **action**: Which question to insert (cluster and stimulus)
- **AT**: Keyword before timestamp
- **timestamp**: When to pause the video (in seconds)

### Condition Syntax

**Cluster/Stimulus Notation:**
- **C5S0** = Cluster 5, Stimulus 0
  - **C** = Cluster
  - **5** = Cluster index (0-based)
  - **S** = Stimulus
  - **0** = Stimulus index within cluster (usually 0 for single-question clusters)

**Operators:**
- **NOT CxSy** = Student got this question WRONG
- **OR** = Logical OR (at least one condition is true)
- **AND** = Logical AND (all conditions must be true - implied by space)

**Examples:**

```
NOT C5S0               Student got cluster 5 wrong
NOT C2S0 OR NOT C4S0   Student got cluster 2 OR cluster 4 wrong (or both)
```

### Action Syntax

**Format:** `CxSy`
- Specifies which question cluster to insert

**Example:** `C8S0` = Insert question from cluster 8, stimulus 0

### Timestamp

**Format:** Number of seconds into the video

**Examples:**
- `66` = Pause at 1:06
- `132` = Pause at 2:12
- `387` = Pause at 6:27

### Complete Rule Examples

**Example 1: Simple condition**
```
"IF NOT C5S0 THEN C8S0 AT 174"
```
**Translation:** If the student got question 5 (about "Producers") wrong on the pretest, pause the video at 2:54 (174 seconds) and ask remedial question 8.

**Example 2: OR condition**
```
"IF NOT C2S0 OR NOT C4S0 THEN C9S0 AT 215"
```
**Translation:** If the student got question 2 (Photosynthesis) OR question 4 (Carbon Cycle) wrong (or both), pause the video at 3:35 and ask question 9.

**Example 3: Multiple concepts**
```
"IF NOT C2S0 OR NOT C3S0 OR NOT C4S0 THEN C14S0 AT 87"
```
**Translation:** If the student missed any of questions 2, 3, or 4, pause at 1:27 and ask question 14.

**Example 4: Always insert**
```
"IF TRUE THEN C25S0 AT 66"
```
**Translation:** Always pause at 1:06 and ask question 25 (regardless of pretest performance).

---

## Complete Examples

### Example 1: Adaptive Video Experiment

**Scenario:** Students take a pretest, then watch 2 videos with adaptive questions based on their pretest performance.

**TDF Structure:**

```json
{
  "tutor": {
    "setspec": {
      "lessonname": "Carbon Cycle Study",
      "stimulusfile": "carbon_questions.json",
      "unitTemplate": [
        {
          "unitname": "Video 1: Matter and Energy",
          "unitinstructions": "Watch the video. Answer questions that appear.",
          "videosession": {
            "videosource": "https://www.youtube.com/watch?v=TitrRpMUt0I",
            "questions": [],
            "questiontimes": []
          },
          "deliverySettings": {
            "drill": 2000000,
            "correctprompt": 2000,
            "reviewstudy": 12000
          }
        },
        {
          "unitname": "Video 2: Carbon Cycle",
          "unitinstructions": "Watch the second video. Answer questions that appear.",
          "videosession": {
            "videosource": "https://www.youtube.com/watch?v=_dYkByQ9Kmg",
            "questions": [],
            "questiontimes": []
          },
          "deliverySettings": {
            "drill": 2000000,
            "correctprompt": 2000,
            "reviewstudy": 12000
          }
        }
      ]
    },
    "unit": [
      {
        "unitname": "pretest",
        "unitinstructions": "Answer the following questions about the Carbon Cycle.",
        "adaptive": ["2,t", "3,t"],
        "adaptiveUnitTemplate": [0, 1],
        "buttontrial": "true",
        "assessmentsession": {
          "randomizegroups": "false",
          "clusterlist": "0-7",
          "permutefinalresult": "0-0",
          "assignrandomclusters": "false",
          "conditiontemplatesbygroup": {
            "groupnames": "A",
            "clustersrepeated": "1",
            "templatesrepeated": "8",
            "group": ["0,f,t,0 0,f,t,0 0,f,t,0 0,f,t,0 0,f,t,0 0,f,t,0 0,f,t,0 0,f,t,0"],
            "initialpositions": "A_1 A_2 A_3 A_4 A_5 A_6 A_7 A_8"
          }
        },
        "adaptiveLogic": {
          "2": [
            "IF NOT C5S0 THEN C8S0 AT 174",
            "IF NOT C2S0 OR NOT C4S0 THEN C9S0 AT 215",
            "IF NOT C6S0 THEN C10S0 AT 308",
            "IF NOT C3S0 THEN C13S0 AT 568"
          ],
          "3": [
            "IF NOT C0S0 THEN C15S0 AT 132",
            "IF NOT C1S0 THEN C16S0 AT 166",
            "IF NOT C4S0 THEN C19S0 AT 373"
          ]
        },
        "deliverySettings": {
          "drill": 2000000,
          "correctprompt": 2000,
          "reviewstudy": 2000
        }
      },
      {
        "unitname": "Final",
        "unitinstructions": "<h3>Thanks!</h3><p>Your answers have been submitted.</p>",
        "countcompletion": true
      }
    ]
  }
}
```

**What Happens:**

1. **Student takes pretest** (questions C0-C7)
2. **System evaluates performance:**
   - Student got C5 (Producer) wrong
   - Student got C2 (Photosynthesis) correct
   - Student got C4 (Carbon Cycle) wrong
3. **System builds Video 1 unit:**
   - Takes `unitTemplate[0]`
   - Evaluates logic for position "2":
     - `IF NOT C5S0 THEN C8S0 AT 174`  TRUE (got C5 wrong)  Add C8 at 174s
     - `IF NOT C2S0 OR NOT C4S0 THEN C9S0 AT 215`  TRUE (got C4 wrong)  Add C9 at 215s
     - `IF NOT C6S0 THEN C10S0 AT 308`  FALSE (got C6 correct)  Skip
   - Inserts video at position 2 with questions [C8, C9] at times [174s, 215s]
4. **System builds Video 2 unit** (similar process for position "3")
5. **Final sequence:**
   - Unit 0: Pretest
   - Unit 1: Video 1 (with adaptive questions)
   - Unit 2: Video 2 (with adaptive questions)
   - Unit 3: Final

### Example 2: Decoding Adaptive Logic

**Pretest Questions (Clusters 0-7):**
- C0S0: "What is Carbon?"
- C1S0: "What is Carbon Dioxide?"
- C2S0: "What is Photosynthesis?"
- C3S0: "What is Cellular Respiration?"
- C4S0: "What is the Carbon Cycle?"
- C5S0: "What is a Producer?"
- C6S0: "What is a Consumer?"
- C7S0: "What is a Decomposer?"

**Adaptive Logic for Video 1:**
```json
"2": [
  "IF NOT C5S0 THEN C8S0 AT 174",
  "IF NOT C2S0 OR NOT C4S0 THEN C9S0 AT 215",
  "IF NOT C6S0 THEN C10S0 AT 308",
  "IF NOT C4S0 OR NOT C6S0 THEN C11S0 AT 367",
  "IF NOT C4S0 OR NOT C7S0 THEN C12S0 AT 441",
  "IF NOT C3S0 THEN C13S0 AT 568"
]
```

**Line-by-line translation:**

| Rule | Translation |
|------|-------------|
| `IF NOT C5S0 THEN C8S0 AT 174` | If student missed "Producer"  pause at 2:54, ask Q8 |
| `IF NOT C2S0 OR NOT C4S0 THEN C9S0 AT 215` | If student missed "Photosynthesis" OR "Carbon Cycle"  pause at 3:35, ask Q9 |
| `IF NOT C6S0 THEN C10S0 AT 308` | If student missed "Consumer"  pause at 5:08, ask Q10 |
| `IF NOT C4S0 OR NOT C6S0 THEN C11S0 AT 367` | If student missed "Carbon Cycle" OR "Consumer"  pause at 6:07, ask Q11 |
| `IF NOT C4S0 OR NOT C7S0 THEN C12S0 AT 441` | If student missed "Carbon Cycle" OR "Decomposer"  pause at 7:21, ask Q12 |
| `IF NOT C3S0 THEN C13S0 AT 568` | If student missed "Cellular Respiration"  pause at 9:28, ask Q13 |

**Example Student Path:**

Student gets C2, C4, and C6 wrong on pretest.

**Video 1 will have:**
-  At 2:54 (174s): **No** question (got C5 correct)
-  At 3:35 (215s): **Q9** (got C4 wrong)
-  At 5:08 (308s): **Q10** (got C6 wrong)
-  At 6:07 (367s): **Q11** (got C4 AND C6 wrong)
-  At 7:21 (441s): **Q12** (got C4 wrong)
-  At 9:28 (568s): **No** question (got C3 correct)

Total: 4 adaptive questions during the video.

---

## Advanced Topics

### Position Numbering

**Why does adaptive start at position "2"?**

Initial unit array:
```
unit[0] = pretest (current unit)
unit[1] = Final
```

We want the final sequence to be:
```
Position 0: pretest
Position 1: (something here)
Position 2: video1   First insertion
Position 3: video2   Second insertion
Position 4: Final
```

The position numbers in `adaptive` represent the **final position** in the completed sequence. The code converts this to array indices using `splice(position - 1, 0, unit)`.

**Processing "2,t":**
- `newUnitIndex = "2"`
- `splice(2 - 1, 0, video1)` = `splice(1, 0, video1)`
- Inserts at index 1
- **Result:** `[pretest, video1, Final]`

**Processing "3,t":**
- `newUnitIndex = "3"`
- `splice(3 - 1, 0, video2)` = `splice(2, 0, video2)`
- Inserts at index 2
- **Result:** `[pretest, video1, video2, Final]`

### Multiple Adaptive Units

**Can multiple units have adaptive properties?**

Yes! Each unit can have its own `adaptive` logic that triggers when that unit completes.

**Example:**
```json
{
  "unit": [
    {
      "unitname": "pretest",
      "adaptive": ["2,t", "3,t"],  // Inserts 2 videos after pretest
      "adaptiveUnitTemplate": [0, 1],
      "adaptiveLogic": { ... }
    },
    // After pretest: [pretest, video1, video2, Final]

    {
      "unitname": "midtest",
      "adaptive": ["5,t"],  // Could insert another unit after midtest
      "adaptiveUnitTemplate": [2],
      "adaptiveLogic": { ... }
    },
    // After midtest: [pretest, video1, video2, midtest, video3, Final]

    { "unitname": "Final", "countcompletion": true }
  ]
}
```

**Important:** Position numbers must account for previously inserted units! If pretest inserts units at positions 2 and 3, and you want to insert after the midtest (which is now at position 3), you need to calculate the new position carefully.

**Best Practice:** Keep it simple - usually only the first unit (pretest/diagnostic) has adaptive logic. Having multiple units with adaptive insertion can become difficult to manage.

### Timing Best Practices

**When choosing question timestamps:**

1. **Match video content:** Pause when the video is explaining the concept being tested
2. **After explanation:** Pause after the explanation, not during
3. **Natural breaks:** Choose moments when the speaker pauses or finishes a sentence
4. **Spacing:** Don't cluster questions too close together (give 20-30 seconds between)

**Example:**
```
Video timeline:
0:00-1:45  Introduction to producers
1:46-2:54  Explanation of photosynthesis  Good time for producer question
2:55-4:20  Discussion of consumers
4:21-5:15  Examples of food chains  Good time for consumer question
```

Corresponding logic:
```json
[
  "IF NOT C5S0 THEN C8S0 AT 174",   // At 2:54, after producer explanation
  "IF NOT C6S0 THEN C10S0 AT 315"   // At 5:15, after consumer explanation
]
```

### Debugging Adaptive Logic

**Check the browser console for logs:**

```
clientConsole(2, 'adaptive schedule');
clientConsole(2, 'Inserting unitTemplates at initialization');
clientConsole(2, 'Inserted', templates.length, 'unitTemplates');
```

**Common issues:**

1. **Video doesn't insert:** Check that `adaptive` uses strings (`"2,t"`), not numbers (`2`)
2. **Wrong questions appear:** Verify cluster indices in adaptiveLogic match your stimulus file
3. **Questions at wrong time:** Check timestamp values (they're in seconds, not minutes)
4. **Logic doesn't trigger:** Ensure adaptiveLogic keys ("2", "3") match position numbers in `adaptive`

---

## Summary

**Key Takeaways:**

1. **Basic videos** use `videosession` with hardcoded questions/times
2. **Adaptive videos** use `unitTemplate` + `adaptive` + `adaptiveLogic`
3. **Mode `t`** creates new units from templates (most common)
4. **Mode `f`** modifies existing units (less common)
5. **Adaptive logic syntax:** `IF <condition> THEN <action> AT <timestamp>`
6. **C5S0** means Cluster 5, Stimulus 0 (first question in cluster 5)
7. **Position numbers** start at 2 because positions 0-1 are pretest and Final

**When to use each approach:**

| Scenario | Approach |
|----------|----------|
| All students see same video with same questions | Static videosession unit |
| Students see different questions based on performance | Adaptive with templates (`t` mode) |
| Everyone sees base questions + some get extra questions | Adaptive with modify (`f` mode) |
| Control condition (no adaptation) | Static videosession units in `tutor.unit` |

---

## See Also

- [Assessment Sessions](assessmentsession-(assessment-units)) - Pretest/posttest design
- [Stimulus Files](Stimulus-files-(content)) - Question content and media
- [Quick Start: Content Creation](Quick-Start-Content-Creation) - Default authoring path
- [Troubleshooting](Troubleshooting) - Issue triage




