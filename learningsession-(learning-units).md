# Learning Sessions (Learning Units)

---

## What is a learning session?

A learning session uses a cognitive memory model to select the next practice question. It estimates performance from prior answers, elapsed time, and the model's configured history variables, then applies a selection policy. Use it for adaptive practice and review. For a predetermined question schedule, use an [assessment session](assessmentsession-(assessment-units)).

A learning unit can include `unitinstructions` before practice. Use an instruction-only unit, with no `learningsession` object, for a transition, explanation, consent, or completion screen that should not generate practice trials.

##  Learning Session Configuration

> Prerequisites: understand [Stimulus Files](Stimulus-files-(content)), [Trial Types Reference](Trial-Types-Reference), and [Learning Algorithms Reference](Learning-Algorithms-Reference) before customizing adaptive behavior.

## Resume and Persistence Behavior

Learning sessions reconstruct practice state from committed history when resumed.

- After each completed trial, the canonical saved record is the history row for that trial.
- On resume, MoFaCTS reconstructs learning state from history and recomputes probabilities fresh.
- The next card shown after resume may differ from the card that was on screen before reload if forgetting or other time-sensitive model inputs have changed.
- A displayed but unanswered card adds no committed practice. Resume reconstructs the engine from its unit-start state and current history, preserving earlier completed work.

Learning sessions are configured in a unit using the `learningsession` tag:

| Fields              | Default        | Explanation                                                                                                                                                                                                                                                                                                                             |
|---------------------|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| clusterlist         | not specified | Space-separated inclusive ranges of zero-based clusters, such as `0-6 12-17`. These make clusters available to adaptive selection; they do not prescribe presentation order. Each range must run from its lower index to its higher index.                              |
| unitMode            | unspecified    | This is the selection algorithm that specifies a method to select the next item to display for the learning session. `thresholdCeiling` and `distance` are the selection options; exact spelling and behavior are defined in [Selection Policy](Learning-Algorithms-Reference#2-selection-policy).                                                                                                 |
| calculateProbability| not specified | A JavaScript-like mathematical body executed by MoFaCTS's bounded interpreter. It must set `p.probability` to a finite value from 0 through 1 and end with `return p`. It may compose approved numeric/history inputs, `Math` primitives, and `pFunc` helpers, but it cannot use arbitrary JavaScript. Invalid formulas fail validation and are never executed as JavaScript. |
| `displayMinSeconds` | 0 | Set this in `deliverySettings`; minimum time before the learner may continue from a timed learning unit. |
| `displayMaxSeconds` | 0 | Set this in `deliverySettings`; maximum time before a timed learning unit advances automatically. |

Learning-session `deliverySettings` are documented in [Content Creation Reference Tables](Content-Creation-Reference-Tables#deliverysettings).

## Progressive course practice

Teachers can combine compatible lessons through [progressive assignments](Class-Setup-and-Assignment-Workflow#progressive-lessons). The selected endpoint supplies the combined instructions and model settings. For authoring, each member's learning unit must have valid canonical clusters, with `maxTrials` and `practiceseconds` zero or omitted.

Combined practice merges clusters with the same normalized `clusterKC` while preserving distinct stimuli by `stimuliSetId + stimulusKC`. Trials retain the original member TDF, stimulus set, item, cluster, and Unit 2 identity. [Shared model evidence](Learning-Algorithms-Reference#shared-model-evidence-across-course-lessons) explains when evidence is shared; [Enrolled Students](Enrolled-Students#progressive-practice) explains the learner's choices.

## Probability expressions and first introductions

For first-introduction behavior, `deliverySettings.studyFirst` can be set to a probability from `0` to `1` to control how often newly introduced items begin with a study trial instead of a normal drill trial. `0` means never, `1` means always, and values such as `0.1`, `0.5`, or `0.9` give that proportion of first introductions a study trial.

- A `calculateProbability` formula receives a data-only snapshot. Raw stimulus/response objects, browser/server globals, DOM, Meteor, network APIs, and credentials are never exposed.
- Formulas may use numeric literals, comments, parentheses, semicolons, `let`/`const` numeric locals, arithmetic, comparisons, Boolean logic, ternaries, and bounded `if/else` statements.
- Approved array inputs support numeric indexing, `.length`, and `.slice()`. Every helper exposed by the MoFaCTS probability runtime is supported: `testFunction`, `mul`, `logitdec`, `recency`, `quaddiffcor`, `quaddiffincor`, `linediffcor`, `linediffincor`, `arrSum`, `errlist`, `componentSpacing`, `spacingLagged`, `ppew`, `ppet`, `ppetw`, `slideppetw`, `ppes`, and `ppesFromTimes`. All deterministic ECMAScript 2022 `Math` constants and functions may be freely composed; `Math.random` remains prohibited.
- A formula may assign `p.probability`, optional Boolean `p.available`, and author-named numeric/Boolean/short literal-string diagnostics. Model inputs are read-only.
- Loops, functions, callbacks, recursion, objects/classes, `new`, imports, async work, computed-property escapes, prototypes/constructors, randomness, and `eval`/`Function` are rejected with a field-path and line/column error.

| Description | Variable | Assignment | Explanation |
| --- | --- | --- | --- |
| Current Indices | p.clusterIndex | cardIndex | The current index of the cluster. |
| | p.stimIndex | stimIndex | The current index of the stimulus. |
| Top-level metrics | p.userTotalResponses | cardProbabilities. numQuestionsAnswered | The total number of questions answered by the user. |
| | p.userCorrectResponses | cardProbabilities.numCorrectAnswers | The total number of correct answers given by the user. |
| Card/cluster metrics | p.questionSuccessCount | card.priorCorrect | The count of successful questions. |
| | p.questionFailureCount | card.priorIncorrect | The count of failed questions. |
| | p.questionTotalTests | p.questionSuccessCount + p.questionFailureCount | The total number of question tests. |
| | p.questionStudyTrialCount | card.priorStudy | The count of study trials for the question. |
| | p.questionSecsSinceLastShown | elapsed (card.lastSeen) | Seconds since the question was last shown. |
| | p.questionSecsSinceFirstShown | elapsed (card.firstSeen) | Seconds since the question was first shown. |
| | p.questionSecsPracticingOthers | secs (card.otherPracticeTime) | Seconds spent practicing other questions. |
| Stimulus/cluster-version metrics | p.stimSecsSinceLastShown | elapsed (stim.lastSeen) | Seconds since the stimulus was last shown. |
| | p.stimSecsSinceFirstShown | elapsed (stim.firstSeen) | Seconds since the stimulus was first shown. |
| | p.stimSecsPracticingOthers | secs (stim.otherPracticeTime) | Seconds spent practicing other stimuli. |
| | p.stimSuccessCount | stim.priorCorrect | The count of successful stimuli. |
| | p.stimFailureCount | stim.priorIncorrect | The count of failed stimuli. |
| | p.stimStudyTrialCount | stim.priorStudy | The count of study trials for the stimulus. |
| | p.responseSuccessCount | p.resp.priorCorrect | The count of successful responses. |
| | p.responseFailureCount | p.resp.priorIncorrect | The count of failed responses. |
| | p.responseOutcomeHistory | JSON.parse(JSON.stringify (p.resp.outcomeStack)) | The outcome history of the response, deep-copied. |
| | p.responseSecsSinceLastShown | elapsed (p.resp.lastSeen) | Seconds since the response was last shown. |
| | p.responseStudyTrialCount | p.resp.priorStudy | The count of study trials for the response. |
| Cluster metrics | p.clusterPreviousCalculatedProbabilities | JSON.parse(JSON.stringify(card.previousCalculatedProbabilities)) | Previously calculated probabilities for this cluster. |
| Cluster metrics | p.clusterOutcomeHistory | JSON.parse(JSON.stringify(card.outcomeStack)) | Outcome history for this cluster. |
| Cluster metrics | p.stimParameters | stimCluster.stims[stimIndex].params.split(',').map((x) => _.floatval(x)) | Parsed numeric params for the current stim. |
| Cluster metrics | p.stimOutcomeHistory | JSON.parse(JSON.stringify(stim.outcomeStack)) | Outcome history for the current stim version. |
| Cluster metrics | p.overallOutcomeHistory | Session-derived from committed history | Outcome history available to the probability model at runtime. |
| Cluster metrics | p.overallStudyHistory | Session-derived from committed history | Practice order array with 1 for studies and 0 for drills. |

Set `p.available = false` to make the current stimulus unavailable to the selection algorithm.

### Starter `calculateProbability` model

For authors who want a practical starting point, this model is a reasonable default for many standard practice lessons:

```javascript
p.y = -0.77 + .665 * pFunc.logitdec( p.overallOutcomeHistory.slice( Math.max(p.overallOutcomeHistory.length-60,  0),   p.overallOutcomeHistory.length),  .966)+ .51* (p.stimSuccessCount) + 11.1 * pFunc.recency(p.stimSecsSinceLastShown,  .443) ; p.probability = 1.0 / (1.0 + Math.exp(-p.y));  return p
```

This is the implemented default expression. Choose and report a different model when the study calls for one; the [algorithm reference](Learning-Algorithms-Reference#1-probability-model) explains its terms.


Example of Learning session unit:
```json
{
  "unitinstructions": "<p>Practice the questions and review the feedback. The lesson selects items using your saved practice history.</p>",
  "unitname": "Learning unit",
  "learningsession": {
    "clusterlist": "0-77",
    "unitMode": "distance",
    "calculateProbability": "p.y = -0.77 + .665 * pFunc.logitdec(p.overallOutcomeHistory.slice(Math.max(p.overallOutcomeHistory.length - 60, 0), p.overallOutcomeHistory.length), .966) + .51 * p.stimSuccessCount + 11.1 * pFunc.recency(p.stimSecsSinceLastShown, .443); p.probability = 1 / (1 + Math.exp(-p.y)); return p"
  },
  "deliverySettings": {
    "allowPhoneticMatching": "true",
    "studyFirst": "0.5",
    "drill": "30000",
    "purestudy": "16000",
    "skipstudy": "false",
    "reviewstudy": "6000",
    "correctprompt": "750",
    "fontsize": "24"
  }
}
```


## Selection modes

Use the [selection policy reference](Learning-Algorithms-Reference#2-selection-policy) for `distance`, `thresholdCeiling`, eligibility constraints, and the target probability.

## See Also

- [Learning Algorithms Reference](Learning-Algorithms-Reference) - Probability model and unitMode details
- [Content Creation Reference Tables](Content-Creation-Reference-Tables) - Delivery settings
- [Assessment Sessions](assessmentsession-(assessment-units)) - Fixed-order tests and quizzes
- [Trial Types Reference](Trial-Types-Reference) - Study, drill, test, button test, and correction trials
- [Troubleshooting](Troubleshooting) - Canonical issue triage

## Operational Validation

1. Validate at least one real student launch for this unit.
2. Verify intended response/timing behavior in Data Output rows.
3. If media is used, verify canonical media references resolve during runtime.
