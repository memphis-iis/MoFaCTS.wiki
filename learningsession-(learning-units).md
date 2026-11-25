# Learning Sessions (Learning Units)

---

## What is a learning session?

A learning session uses a cognitive memory model to select the next practice question. It estimates performance from prior answers, elapsed time, and the model's configured history variables, then applies a selection policy. Use it for adaptive practice and review. For a predetermined question schedule, use an [assessment session](assessmentsession-(assessment-units)).

A learning unit can include `unitinstructions` before practice. Use an instruction-only unit, with no `learningsession` object, for a transition, explanation, consent, or completion screen that should not generate practice trials.

## Configure a learning unit

> Prerequisites: understand [Stimulus Files](Stimulus-files-(content)), [Trial Types Reference](Trial-Types-Reference), and [Learning Algorithms Reference](Learning-Algorithms-Reference) before customizing adaptive behavior.

Set these fields inside `tutor.unit[].learningsession`.

| Field | Default | Use |
| --- | --- | --- |
| `clusterlist` | Unset | Choose eligible clusters using space-separated inclusive zero-based ranges such as `"0-6 12-17"`. Each range runs from lower to higher index. Selection supplies presentation order. |
| `unitMode` | Distance selection | Choose `thresholdCeiling` or `distance`. [Selection policy](Learning-Algorithms-Reference#2-selection-policy) |
| `calculateProbability` | Default logistic model | Supply a custom expression when your study needs a different computation. [Probability expression syntax and fields](Learning-Algorithms-Reference#custom-probability-expressions) |
| `maxTrials` | `0` | Set a positive integer to end the unit after that many scored responses in the current learning-unit attempt. Study-only trials are excluded. Zero leaves the count unrestricted. |

Use the [delivery settings reference](Content-Creation-Reference-Tables#deliverysettings) for first-study probability, timed advancement, response windows, and feedback.

## Resume and Persistence Behavior

Completed trials are recorded in history. On resume, the learning unit rebuilds the model from applicable saved history and recalculates probabilities using the current clock. A card that was visible without a submitted answer may be replaced by a different choice. The counted scored trials in the current attempt can contribute to `maxTrials` across resumption.

## Ending the unit

Use `maxTrials` for a response-count limit. That limit can end the unit even if a display minimum or practice-time limit is also configured. If either `displayMinSeconds` or `displayMaxSeconds` is positive, the learner-facing display timers govern time-based advancement. Otherwise a positive `practiceseconds` can complete the unit at a completion check, once its selected clock exceeds the limit. Without an automatic end condition, the learner advances manually when Continue is available. [Timing settings](Content-Creation-Reference-Tables#timing-scheduling-and-answer-controls)

## Progressive course practice

Teachers can combine compatible lessons through [progressive assignments](Class-Setup-and-Assignment-Workflow#progressive-lessons). The selected endpoint supplies the combined instructions and model settings. For authoring, each member's learning unit must have valid canonical clusters, with `maxTrials` and `practiceseconds` zero or omitted.

Combined practice merges clusters with the same normalized `clusterKC` while preserving distinct stimuli by `stimuliSetId + stimulusKC`. Trials retain the original member TDF, stimulus set, item, cluster, and Unit 2 identity. [Shared model evidence](Learning-Algorithms-Reference#shared-model-evidence-across-course-lessons) explains when evidence is shared; [Enrolled Students](Enrolled-Students#progressive-practice) explains the learner's choices.

## Probability expressions and first introductions

Set a positive `studyFirst` to show some first introductions as study trials. The stimuli in a cluster share the cluster's introduction state. Configure a positive `purestudy` if readers need time to study the answer. [Delivery settings](Content-Creation-Reference-Tables#timing-scheduling-and-answer-controls)

Use the [probability expression reference](Learning-Algorithms-Reference#custom-probability-expressions) for the input fields, available helpers, and requirements for returning a probability.

### Example learning unit

This unit uses the [default probability model](Learning-Algorithms-Reference#default-model) and sets its own practice timing. Its cluster range requires at least 78 stimulus clusters. To try it with the [starter lesson](Quick-Start-Content-Creation#create-and-test-a-lesson), set the range to `"0-0"` and keep that package's stimulus filename.

```json
{
  "unitinstructions": "<p>Practice the questions and review the feedback. The lesson selects items using your saved practice history.</p>",
  "unitname": "Learning unit",
  "learningsession": {
    "clusterlist": "0-77",
    "unitMode": "distance"
  },
  "deliverySettings": {
    "studyFirst": 0.5,
    "drill": 30000,
    "purestudy": 16000,
    "skipstudy": "false",
    "reviewstudy": 6000,
    "correctprompt": 750,
    "fontsize": 24
  }
}
```


## See Also

- [Learning Algorithms Reference](Learning-Algorithms-Reference) - Probability model and unitMode details
- [Content Creation Reference Tables](Content-Creation-Reference-Tables) - Delivery settings
- [Assessment Sessions](assessmentsession-(assessment-units)) - Fixed-order tests and quizzes
- [Trial Types Reference](Trial-Types-Reference) - Study, drill, test, button test, and correction trials
- [Troubleshooting](Troubleshooting) - Canonical issue triage

## Operational Validation

1. Launch the unit with a test learner account.
2. Verify intended response/timing behavior in Data Output rows.
3. If media is used, verify canonical media references resolve during runtime.
