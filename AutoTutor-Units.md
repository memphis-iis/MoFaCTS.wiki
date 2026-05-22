# AutoTutor Units

**Last Updated:** 2026-05-22 | **For:** Content Authors, Researchers, Developers | **Level:** Advanced

## Overview

AutoTutor units add a one-question conversational tutoring activity to MoFaCTS. A learner sees a question prompt, answers in a chat interface, and receives short tutor replies generated through OpenRouter. The tutor evaluates each answer against authored expectations and misconceptions, updates a structured tutor state, and unlocks a Continue button when the authored completion rule is met.

Current implementation scope:

- one AutoTutor unit represents one question;
- the unit type is `autotutorsession`;
- the question prompt is stored as normal stimulus display content;
- the structured AutoTutor script is stored in the stimulus file under `stim.autoTutor`;
- OpenRouter is called from the browser using the key and model authored in the TDF;
- each learner turn is saved as a normal MoFaCTS history row and appears in Data Download.

## Package Layout

An AutoTutor package uses the same two-file JSON package shape as ordinary MoFaCTS content:

1. a TDF JSON file;
2. a stimulus JSON file.

The TDF controls lesson/session settings and unit structure. The stimulus file contains the content materials, including the prompt and the structured AutoTutor script.

Use unique filenames inside the package. The TDF JSON filename is the primary package identity. If another user already owns a TDF with that filename, upload fails and the author must choose a unique TDF JSON filename or obtain access from the owner.

## TDF Fields

### `setspec`

AutoTutor uses these `setspec` fields:

| Field | Required | Notes |
| --- | --- | --- |
| `lessonname` | yes | Display name on the Learning Dashboard. |
| `stimulusfile` | yes | Must exactly match the stimulus JSON filename in the package. |
| `userselect` | recommended | Use `"true"` to show the lesson on the Learning Dashboard. |
| `openRouterApiKey` | yes | Browser-visible OpenRouter key used for AutoTutor calls. Treat this as a local/config secret, not a public repository value. |
| `openRouterModel` | yes unless set on the unit | Default OpenRouter model, for example `openai/gpt-4.1-mini`. |
| `tags` | optional | Useful labels such as `autotutor`, topic, or course. |

Important security behavior: the current AutoTutor implementation intentionally sends the OpenRouter key to the browser so the client can call OpenRouter directly. Do not put real keys in GitHub-tracked public packages.

### `unit`

An AutoTutor unit has an `autotutorsession` object:

```json
{
  "unitname": "Confidence Interval AutoTutor",
  "autotutorsession": {
    "cluster": 0,
    "openRouterModel": "openai/gpt-4.1-mini",
    "graduation": {
      "minExpectationScore": 1,
      "requireNoCurrentMisconceptions": true,
      "maxTurns": 20
    }
  }
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `cluster` | yes | Zero-based cluster index in the stimulus file. The current implementation uses the first stim in that cluster. |
| `openRouterModel` | optional | Overrides `setspec.openRouterModel` for this unit. |
| `graduation.minExpectationScore` | yes | Completion threshold from `0` to `1`, computed from covered expectations minus current misconceptions. |
| `graduation.requireNoCurrentMisconceptions` | yes | When `true`, the learner cannot complete while any current misconception flag is true. |
| `graduation.maxTurns` | yes | Hard turn cap for the conversation. |

There is also a fixed runtime cost cap of 20 cents per AutoTutor session. If the cap is exceeded, the session stops and the learner can review the conversation before continuing.

## Stimulus File Fields

The stimulus file keeps structured content. For AutoTutor, the first stim in the referenced cluster should include:

- `display.text`: the question prompt shown to the learner;
- `autoTutor`: the authored tutoring script.

Example shape:

```json
{
  "setspec": {
    "clusters": [
      {
        "stims": [
          {
            "display": {
              "text": "A researcher reports a 95% confidence interval of [42, 50] for a population mean. What does the 95% mean?"
            },
            "autoTutor": {
              "id": "stats_confidence_interval_001",
              "topic": "Confidence intervals",
              "learningGoal": "Explain the repeated-sampling interpretation without treating a fixed interval as probabilistic.",
              "idealAnswer": "If we repeatedly sampled from the same population and computed confidence intervals the same way, about 95% of those intervals would contain the true population mean. For this particular interval, the parameter is fixed, so the interval either contains it or it does not.",
              "expectations": [],
              "misconceptions": [],
              "dialogPolicy": {},
              "summary": "A 95% confidence interval describes the long-run success rate of the method, not a 95% probability for one already-computed interval."
            }
          }
        ]
      }
    ]
  }
}
```

### `autoTutor.expectations`

Each expectation represents one idea the learner should express.

```json
{
  "id": "E1",
  "label": "repeated-sampling interpretation",
  "proposition": "The 95% refers to the long-run success rate of the interval procedure over repeated samples.",
  "acceptableVariants": [
    "If we repeated the study many times, about 95% of the intervals would capture the true mean."
  ],
  "commonPartialAnswers": [
    "It means we are 95% confident."
  ],
  "hints": [
    "Think about what would happen if the researcher repeated the whole sampling procedure many times."
  ],
  "prompts": [
    {
      "stem": "Over many repeated samples, about 95% of the computed intervals would...",
      "target": "contain the true mean"
    }
  ],
  "assertion": "The 95% refers to the long-run behavior of the procedure across repeated samples."
}
```

### `autoTutor.misconceptions`

Each misconception describes a common wrong interpretation and how to repair it.

```json
{
  "id": "M1",
  "label": "posterior-probability misconception",
  "misconception": "There is a 95% probability that the true mean lies inside this specific interval.",
  "detectionCues": [
    "The student says there is a 95% chance the mean is between 42 and 50."
  ],
  "contrastWithExpectations": ["E1", "E2"],
  "correction": "The 95% describes the long-run reliability of the method, not the probability that this fixed interval contains the fixed mean.",
  "repairQuestion": "So what would happen if we repeated the same sampling and interval-construction process many times?"
}
```

### `autoTutor.dialogPolicy`

`dialogPolicy` is author guidance for the tutor controller. It should describe:

- whether expectations may be satisfied in any order;
- required and optional expectation IDs;
- what to do when the learner is close, wrong, or stuck;
- the completion rule in human-readable form.

The runtime completion threshold is still controlled by `autotutorsession.graduation`.

## LLM Response Contract

The LLM is instructed to return JSON only. The response contains:

- `stateUpdate.expectations`: every authored expectation ID mapped to `{ current, evidence }`;
- `stateUpdate.misconceptions`: every authored misconception ID mapped to `{ current, evidence }`;
- `stateUpdate.answerQuality`: `low`, `partial`, or `high`;
- `stateUpdate.studentAskedQuestion`: boolean;
- `stateUpdate.selectedMove`: the controller move selected for this turn;
- `tutorMessage`: the message shown to the learner.

The runtime rejects responses that omit authored IDs or include unknown expectation/misconception IDs.

## Learner Experience

The learner sees:

1. the AutoTutor question prompt;
2. a chat surface;
3. progress, turn count, and approximate OpenRouter cost;
4. a Continue button at the bottom.

The Continue button is disabled until the session is complete. After completion, the chat remains visible so the learner can review the conversation before continuing.

## Resume Behavior

AutoTutor resumes from saved MoFaCTS history rows. When the learner returns to the unit, MoFaCTS loads prior AutoTutor turn rows for the current user, TDF, and unit number, then reconstructs:

- the visible chat transcript;
- expectation coverage;
- misconception flags;
- answer quality;
- selected move;
- progress;
- cost;
- completion state.

If the saved history is malformed, the runtime should fail clearly rather than silently restarting with inconsistent state.

## Data Output

Each AutoTutor learner turn is saved as one history row and exported in the normal Data Download TSV.

Important fields:

| TSV column | AutoTutor value |
| --- | --- |
| `Level (Unittype)` | `autotutor` |
| `Selection` | `autotutor-chat` |
| `Action` | `autotutor-turn` or `autotutor-complete` |
| `Input` | Learner chat message. |
| `Outcome` | `INCORRECT` for incomplete turns, `CORRECT` when the turn completes the session. |
| `Student Response Type` | `ATTEMPT` |
| `Student Response Subtype` | `autotutor` |
| `Tutor Response Type` | `HINT_MSG` or `RESULT` |
| `Feedback Classification` | `autotutor` or `correct` |
| `Feedback Text` | Tutor chat reply. |
| `CF (Display Order)` | AutoTutor turn count. |
| `CF (Stim File Index)` | AutoTutor cluster index. |
| `CF (Correct Answer)` | Authored `idealAnswer`. |
| `CF (Note)` | JSON summary with expectation coverage, misconception flags, selected move, progress, cost, model, completion, and stop state. |
| `Event Type` | `autotutor-turn` |

Researchers should parse `CF (Note)` as JSON for structured AutoTutor state. The chat text itself is available through `Input` and `Feedback Text`.

## Operational Notes

- Missing `openRouterApiKey`, missing model, missing `autotutorsession.graduation`, missing `display.text`, or missing `stim.autoTutor` are configuration errors.
- OpenRouter failures are shown as service/configuration errors in the AutoTutor UI. Non-JSON OpenRouter responses and missing `usage.cost` fail clearly because AutoTutor must enforce the 20 cent cap.
- Malformed LLM JSON, omitted expectation IDs, omitted misconception IDs, or unknown IDs are runtime contract errors. The runtime also accepts a fenced JSON block if the JSON envelope inside it is valid.
- A tutor turn is committed to MoFaCTS history before the visible AutoTutor state advances. If history storage fails, the turn fails instead of creating an unsaved visible chat state.
- Resume validates that saved history matches the current script ID and authored expectation/misconception IDs. Editing a script after learners have saved rows can intentionally block resume if the IDs no longer match.
- The package upload validator checks AutoTutor content and should reject invalid AutoTutor scripts before learners reach them.

## See Also

- [Content Creation Reference Tables](Content-Creation-Reference-Tables)
- [Stimulus Files (Content)](Stimulus-files-(content))
- [Data Output and Reports](Data-Output)
- [Troubleshooting](Troubleshooting)
