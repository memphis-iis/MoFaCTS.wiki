# MoFaCTS Trial Types Reference

Trial types control presentation and feedback. Use `s`, `d`, `t`, and `h` when authoring assessment schedules. Learning units normally choose study or drill based on the model and delivery settings. A unit's trial behavior comes from its configuration, regardless of its title.

## Types and feedback

| Code | Type | Learner behavior | Answer feedback |
| --- | --- | --- | --- |
| `s` | Study | Read the question and displayed answer. The configured study interval advances the trial. | The answer is visible during study. |
| `d` | Drill | Type or select an answer. | Correct answers use `correctprompt`; incorrect answers/timeouts use `reviewstudy`. |
| `t` | Test | Submit an answer in the authored input mode. | No answer-feedback phase. |
| `h` | Button test | Use the schedule input-method code `b` with `h` for a button-choice test. | No answer-feedback phase. |

Durations are in milliseconds. Zero `correctprompt` or `reviewstudy` skips that outcome's drill feedback phase. Tests `t` and `h` bypass answer feedback even when these durations are positive. Study uses `purestudy`. History leaves feedback text and type empty when no answer-feedback phase occurs.

## Assessment schedule entries

An entry has four comma-separated fields:

```text
stimulusIndex,inputMethod,trialType,location
```

The first field selects the zero-based stimulus within the cluster or uses `r` with [assessment random choices](assessmentsession-(assessment-units)#field-reference-assessmentsession). The `location` positions it relative to the template start. Input method `b` requests buttons. Use `f` for typed input and omit unit-level buttons and stimulus-level choices. The old trial-type codes `i` and `f` are unsupported.

```text
0,f,d,0
1,b,h,1
2,f,t,2
```

These entries illustrate drill, button test and typed test. Put them inside the assessment group's template structure; they are not a complete TDF. Prepared transitions and resume retain the authored input method, including a button-mode study introduction with one answer.

The assessment scheduler also accepts `z` in the third field. It chooses study with probability 0.1 and drill otherwise when building the schedule. The saved schedule records the resulting `s` or `d` for resumption and export.

Edit trial logic in the owning package. [Updating content with existing attempts](Quick-Start-Content-Creation#updating-content-that-has-existing-attempts)

## Correction settings

To require a correction, use a drill trial `d`, set `forceCorrection` to true, and set a positive `reviewstudy` duration. After incorrect feedback the learner enters the current correct answer. The correction check trims leading and trailing spaces and ignores case. A wrong correction keeps the prompt open. Set `forceCorrectPrompt` to customize its instruction. The learner can still leave the lesson.

The runtime recognizes the older `m` (mandatory correction) and `n` (timed correction) codes. Both bypass the feedback phase in the current card runtime, so neither reaches the correction prompt. This also leaves `forcecorrecttimeout` without an active timed correction path. Use the drill configuration above when the study requires a correction. [Delivery settings](Content-Creation-Reference-Tables#timing-scheduling-and-answer-controls)

## Sequence examples

Use these as sequences when defining a schedule:

- Initial learning: `s → s → d → d → t`.
- Spaced review: `s → d → t → s → t`.
- Practice with correction: `s → d → d → t`, with the drill correction settings above.

## Timer Behavior

Use the [runtime timer contract](Content-Creation-Reference-Tables#runtime-timer-contract) to configure the presentation and response window, including audio and activity resets. For historical data, first identify the collection build using [Timer Behavior Depends on the Collection Build](Data-Output#timer-behavior-depends-on-the-collection-build).

Exported `0` and `-1` timing sentinels and study-only rows require type-specific interpretation. [Interpreting trial timing](Data-Output#interpreting-trial-timing)

---

## Related references

- [Assessment Sessions](assessmentsession-(assessment-units)) — fixed schedules and input-method codes.
- [Learning Sessions](learningsession-(learning-units)) — adaptive practice.
- [Content Creation Reference Tables](Content-Creation-Reference-Tables) — delivery fields.
- [Stimulus Files](Stimulus-files-(content)) — prompts, answers and media.
