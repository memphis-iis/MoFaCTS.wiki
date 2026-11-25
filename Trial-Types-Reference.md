# MoFaCTS Trial Types Reference

Trial types control presentation, response and feedback. The current runtime supports `s`, `d`, `t`, `h`, `m` and `n`. Assessment units use a fixed authored schedule; learning units choose study, drill or test trials through their learning model. A unit's title does not determine its trial type.

## Types and feedback

| Code | Type | Learner behavior | Answer feedback |
| --- | --- | --- | --- |
| `s` | Study | Read the question and displayed answer; advance after the study timer. | The answer is visible during study. |
| `d` | Drill | Type or select an answer. | Correct answers use `correctprompt`; incorrect answers/timeouts use `reviewstudy`. |
| `t` | Test | Submit an answer in the authored input mode. | No answer-feedback phase. |
| `h` | Button test | Select a button answer. | No answer-feedback phase. |
| `m` | Mandatory correction | After an incorrect answer, enter the displayed correct answer before continuing. | Uses the force-correction stage. |
| `n` | Timed correction | After an incorrect answer, enter the correct answer or wait for `forcecorrecttimeout`. | Uses the force-correction stage with a time limit. |

Durations are milliseconds. Zero `correctprompt` or `reviewstudy` skips that outcome's ordinary feedback phase. Tests `t` and `h` show no answer feedback even if these durations are positive. Study uses `purestudy`. There are no separate correct/incorrect feedback visibility switches. History leaves feedback text and type empty when no answer-feedback phase occurs.

`m` requires a matching correction; `n` also accepts a matching correction but can leave that stage after its timeout. `forceCorrectPrompt` supplies the correction instruction, not a separate question answer or scoring rule. A wrong mandatory correction does not advance. Authors should verify the intended correction flow with their actual lesson settings.

## Assessment schedule entries

An entry has four comma-separated fields:

```text
stimulusIndex,inputMethod,trialType,location
```

The first field selects the zero-based stimulus within the cluster (or the supported random choice marker); `location` positions it relative to the template start. The input method is `b` for buttons or `f` for typed input. It is separate from the trial type. In particular, `f` is not a fast-study trial code. The old trial codes `i` and `f` are unsupported.

```text
0,f,d,0
1,b,h,1
2,f,t,2
```

These entries illustrate drill, button test and typed test. Put them inside the assessment group's template structure; they are not a complete TDF. Prepared transitions and resume retain the authored input method, including a button-mode study introduction with one answer.

The lesson editor changes the TDF. Course assignment tools select uploaded lessons; they do not redefine trial logic. Download and edit the owning package, then review the update confirmation before applying it. See [Assessment Sessions](assessmentsession-(assessment-units)) for offsets, group positions and schedule generation.

## Correction settings

Configure the correction instruction and timeout through `forceCorrectPrompt` and `forcecorrecttimeout`; `forceCorrection` can also request correction where the feedback flow permits it. Their defaults and the ordinary study/feedback durations are defined in [Delivery Settings](Content-Creation-Reference-Tables#timing-scheduling-and-answer-controls).

There is no current trial-type contract that enables a Help button specifically for `t` or an instructional-test code. Use the lesson's actual authored instructional content and supported controls.

## Sequence examples

These examples describe pedagogical order, not complete schedule templates:

- Initial learning: `s → s → d → d → t`.
- Spaced review: `s → d → t → s → t`.
- Correction practice: `s → n → d → m → t`.
- Mastery practice: `s → d → m → m → t`.

## Timer Behavior

Use the [runtime timer contract](Content-Creation-Reference-Tables#runtime-timer-contract) to configure the presentation and response window, including audio and activity resets. For historical data, first identify the collection build using [Timer Behavior Depends on the Collection Build](Data-Output#timer-behavior-depends-on-the-collection-build).

An internal trial type such as `t` is not determined by the unit's label: a unit named `Posttest` can contain drill-style trials. Exported `0`/`-1` timing sentinel values and study-only rows require type-specific interpretation. See [Interpreting Trial Timing](Data-Output#interpreting-trial-timing) for timestamp origins, no-input substitutions, and duration formulas.

---

## Related references

- [Assessment Sessions](assessmentsession-(assessment-units)) — fixed schedules and input-method codes.
- [Learning Sessions](learningsession-(learning-units)) — adaptive practice.
- [Content Creation Reference Tables](Content-Creation-Reference-Tables) — delivery fields.
- [Stimulus Files](Stimulus-files-(content)) — prompts, answers and media.
