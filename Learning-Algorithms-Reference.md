# Learning Algorithms Reference

This reference explains adaptive learning-session scheduling and the model identities shared with model-linked SPARC practice. Use it when selecting or interpreting a model for a study. Authors can configure units through [Learning Sessions](learningsession-(learning-units)); categorized dialogue move selection has its own [SPARC instructional cycle](SPARC-Instructional-Cycle-Specification).

## Practical Summary

MoFaCTS currently uses:

- a configurable logistic probability model, and
- a selection policy (`unitMode`) that decides which item to show next using those probabilities.

In learning sessions, the most important selection mode is `distance`, which picks the item closest to an optimal target probability in logit space.

Probability preparation uses one captured evaluation time for the selection pass. Time-based predictors use that shared reference, so computation order does not give each candidate a different clock value.

## Shared model evidence across course lessons

Lessons in the same course can intentionally share evidence for a knowledge component by using the same `clusterKC`. Shared model scope combines the learner, course, and normalized cluster identity. Standalone practice uses a lesson scope, so matching a concept name alone does not merge all of a learner's unrelated practice.

When a course assignment selects an experimental condition, MoFaCTS keeps the assignment linked to the parent lesson and saves practice under the condition the learner received. On return, the adaptive model uses that condition's practice history. The learning unit can also draw on matching concepts from the same course. If two conditions should keep their evidence separate, give their concepts distinct `clusterKC` values.

Authors can place `clusterKC` on the cluster. That cluster-level identity takes precedence over per-stimulus cluster values. String cluster identities are trimmed and normalized to lowercase. Use the same identity for the same concept, and distinct identities for concepts whose evidence should remain separate. Numeric identities remain supported, but reusing an identity across course lessons has consequences for model evidence.

Course-scoped model evidence and assignment progress serve different purposes: shared practice can inform a concept's model, while the assignment retains its own launch and completion scope. Model-linked SPARC and ordinary card practice use the shared history contract rather than separate model stores.

## Where This Lives in Code

- Unit-engine app facade: `mofacts/client/views/experiment/unitEngine.ts`
- Learning-session engine: `learning-components/units/learning-session/LearningSessionUnitEngine.ts`
- Probability calculation: `learning-components/models/adaptive-logistic/probabilityCalculation.ts`
- Selection policies: `learning-components/models/adaptive-logistic/selectionPolicy.ts`
- Shared scope and cluster identities: `learning-components/runtime/sharedModelPracticeIdentity.ts`
- Author-facing tooltip definitions for `unitMode` and `calculateProbability`: `mofacts/client/lib/tooltipContent.ts`

Unit registration and application integration follow the [developer runtime contract](Developer-Reference-Guide#card-runtime-and-state-machine).

## 1) Probability Model

### Default model

If a unit does not provide its own `calculateProbability`, MoFaCTS uses a default logistic model (`defaultProbFunction`):

```javascript
p.y = -0.77
  + 0.665 * pFunc.logitdec(
    p.overallOutcomeHistory.slice(Math.max(p.overallOutcomeHistory.length - 60, 0), p.overallOutcomeHistory.length),
    0.966
  )
  + 0.51 * p.stimSuccessCount
  + 11.1 * pFunc.recency(p.stimSecsSinceLastShown, 0.443);
p.probability = 1 / (1 + Math.exp(-p.y));
return p;
```

### Inputs used

The default logit uses the latest 60 recorded outcomes at most, the stimulus's previous success count, and seconds since the stimulus was last shown. For `logitdec`, give the newest outcome weight 1 and multiply by the decay for each step back. Add one success and one failure before the oldest retained outcome with the weight for that earlier position. Take the natural log of weighted successes divided by weighted failures. With no recorded outcomes, the two starting counts yield a logit of zero.

The `recency(age, d)` helper returns `(1 + age)^(-d)` for a nonzero age in seconds. It returns zero when age is zero, including when the stimulus has no prior exposure timestamp. Custom probability expressions can use additional history in `p`. The probability estimate feeds scheduling and progress displays. It measures predicted correctness under the model.

### Custom probability expressions

Set `learningsession.calculateProbability` to a formula that assigns a finite `p.probability` from 0 through 1 and ends with `return p`. Set `p.available = false` to exclude the current candidate. Omitting `p.available` leaves the candidate eligible under the other selection rules. Use a Boolean when supplying it. Diagnostic outputs can be finite numbers, Booleans, or strings of up to 256 characters.

The interpreter accepts arithmetic, comparisons, Boolean logic, ternaries, bounded `if/else` statements, and `let` or `const` locals. Numeric array inputs support indexing, `.length`, and `.slice()`. It accepts deterministic ECMAScript 2022 `Math` operations. Loops, functions, callbacks, raw application objects, browser and server globals, dynamic property access outside numeric array indexing, and `Math.random` are unavailable. Errors identify the field and, when available, the formula location.

Approved `pFunc` helpers are `testFunction`, `mul`, `logitdec`, `recency`, `quaddiffcor`, `quaddiffincor`, `linediffcor`, `linediffincor`, `arrSum`, `errlist`, `componentSpacing`, `spacingLagged`, `ppew`, `ppet`, `ppetw`, `slideppetw`, `ppes`, and `ppesFromTimes`. For helper arguments and computation, see [probabilityFunctions.ts](https://github.com/memphis-iis/MoFaCTS/blob/main/learning-components/models/adaptive-logistic/probabilityFunctions.ts).

#### Model input fields

Fields below are properties of `p`. The interpreter exposes finite scalar numbers and numeric arrays as read-only inputs. Time histories contain client event timestamps in milliseconds. Lagged spacing is computed from differences between these timestamps and stays in milliseconds. The `Secs` fields are in seconds. Elapsed time is zero until the relevant identity has a first or last exposure.

- **Candidate.** `i` is the zero-based position in the current probability pass. `clusterIndex` identifies the cluster and `stimIndex` identifies the stimulus within it.
- **Learner model.** `userTotalResponses` counts answered trials and `userCorrectResponses` counts correct ones. Study exposures are separate.
- **Cluster counts.** `questionSuccessCount`, `questionFailureCount`, `questionTotalTests`, and `questionStudyTrialCount` count correct, incorrect, combined answered, and study trials for the cluster.
- **Cluster timing.** `questionSecsSinceLastShown`, `questionSecsSinceFirstShown`, `questionSecsPracticingOthers`, `questionTimeHistory`, and `questionSpacingLagged` track exposure recency, time on other clusters, and event and spacing series.
- **Cluster history.** `clusterPreviousCalculatedProbabilities` stores estimates collected at selection. `clusterOutcomeHistory` stores binary scored outcomes.
- **Stimulus counts.** `stimSuccessCount`, `stimFailureCount`, `stimTotalTests`, and `stimStudyTrialCount` count correct, incorrect, combined answered, and study trials for the current stimulus version.
- **Stimulus timing.** `stimSecsSinceLastShown`, `stimSecsSinceFirstShown`, `stimSecsPracticingOthers`, `stimTimeHistory`, and `stimSpacingLagged` track exposure and timing for the current stimulus version.
- **Stimulus history and parameters.** `stimPreviousCalculatedProbabilities` holds earlier selected estimates, `stimOutcomeHistory` holds binary scored outcomes, and `stimParameters` holds numeric stimulus parameters. A nonzero effective delivery threshold substitutes for the second parameter in the expression's inputs.
- **Response counts.** `responseSuccessCount`, `responseFailureCount`, `responseTotalTests`, and `responseStudyTrialCount` track trials associated with the normalized target answer.
- **Response timing and history.** `responseSecsSinceLastShown`, `responseOutcomeHistory`, `responseTimeHistory`, and `responseSpacingLagged` track recency and event series for that response identity.
- **Across practice.** `overallOutcomeHistory` records 1 for correct and 0 for incorrect. `overallStudyHistory` records 1 for study and 0 for either scored outcome.
- **Item aggregates.** `crowdStimSuccessCount`, `crowdStimFailureCount`, and `crowdStimTotalTests` initially count aggregate correct, incorrect, and total scored outcomes for the stimulus set and item identity.

The initial item aggregates include eligible scored practice and omit study exposures and timeout responses. The running learner model can increment its in-memory counts as the learner answers. These inputs can change across runs with different aggregate data. The default formula above uses the learner's own model inputs.

Each formula is limited to 32 KiB, 2,000 syntax-tree nodes, nesting depth 64, 50,000 evaluation steps, and 10,000 elements per input array. Long histories can exceed an input limit even when the formula uses only a short slice.

## 2) Selection Policy

Once each candidate item has a probability estimate, `unitMode` determines selection.

### `distance` mode (primary learning-session mode)

`distance` computes:

```text
dist = | logit(p_item) - logit(p_optimal) |
```

and picks the item with minimum distance from the eligible candidates. Hidden and model-practice-only stimuli are excluded. Formulas can mark candidates unavailable. When `forceSpacing` is enabled, an introduced cluster becomes eligible again after two intervening model-practice trials. Ties retain the first qualifying candidate in traversal order.

Interpretation:

- A configured `deliverySettings.optimalThreshold` strictly between 0 and 1 supplies the target. If the setting does not provide an interior value, selection can read the second stimulus parameter. [Delivery settings](Content-Creation-Reference-Tables#timing-scheduling-and-answer-controls) · [Stimulus parameters](Stimulus-files-(content)#setspec)
- The current distance implementation treats a target logit of zero as missing. A target of 0.5 can therefore fail at selection, including when a ceiling search reaches distance selection. Use a supported target when authoring a distance lesson and verify the chosen configuration in practice.
- The current distance search also skips candidates whose logit gap is 50 or larger. Exact item probabilities of 0 and 1 lead to infinite or undefined gaps. Avoid those endpoints in a custom model when the item should remain selectable.

### `thresholdCeiling` mode

Use the exact case-sensitive value `thresholdCeiling`. It selects the highest eligible probability strictly above zero and below the ceiling. If the search finds no qualifying item, the unit tries distance selection. Omitted and unrecognized modes use distance selection. If selection produces no card and the completion rule has not been met, the unit reports an error.

## 3) Worked Interpretation of Distance

Suppose target probability is `0.80`.

1. Compute each candidate item's current `p_item`.
2. Convert both `p_item` and `0.80` to logits.
3. Pick the item with smallest absolute logit gap.

The comparison is in the model's log-odds scale. Equal differences in probability need not be equal logit distances, especially near 0 or 1.

## 4) Relationship to Literature

The current implementation aligns most directly with this lineage:

- Knowledge Tracing tradition: student knowledge/performance inference from sequential responses.
- Logistic performance-factor modeling: correctness predicted from prior successes/failures and related factors.
- Spacing/recency effects: timing between practices matters for retention and scheduling.

Record the model expression and selection policy used when reporting study results.

## References

1. Corbett, A. T., & Anderson, J. R. (1994). Knowledge tracing: Modeling the acquisition of procedural knowledge. User Modeling and User-Adapted Interaction, 4, 253-278. https://doi.org/10.1007/BF01099821
2. Pavlik, P. I., Cen, H., & Koedinger, K. R. (2009). Performance Factors Analysis - A New Alternative to Knowledge Tracing. In AIED 2009. https://doi.org/10.3233/978-1-60750-028-5-531
3. Cen, H., Koedinger, K. R., & Junker, B. (2006). Learning Factors Analysis - A General Method for Cognitive Model Evaluation and Improvement. ITS 2006. https://doi.org/10.1007/11774303_17
4. Cepeda, N. J., Pashler, H., Vul, E., Wixted, J. T., & Rohrer, D. (2006). Distributed practice in verbal recall tasks: A review and quantitative synthesis. Psychological Bulletin, 132(3), 354-380. https://doi.org/10.1037/0033-2909.132.3.354

## See Also

- [Learning Sessions](learningsession-(learning-units))
- [AutoTutor Sessions](AutoTutor-Sessions)
- [Developer Reference Guide](Developer-Reference-Guide)
- [Content Creation Reference Tables](Content-Creation-Reference-Tables)
- [Settings.json Reference](Settings-json-Reference)
- [Troubleshooting](Troubleshooting)
