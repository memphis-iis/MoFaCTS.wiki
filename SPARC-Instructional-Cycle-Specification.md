# SPARC Instructional Cycle Specification

**Status:** Specification for the initial implementation; application changes are not yet implemented. **Decision date:** October 9, 2026.

Extend the existing SPARC production loop. Productions select moves and targets; primitive actions carry them out. Build separate student-selected and agent-selected versions using shared primitives. Add a passive probability calculation from logit changes saved in existing response history. Keep the current AI scoring contract.

This document records the user's decisions. Component names below describe responsibilities; they do not authorize duplicate registries, new controllers, or parallel representations of existing state. Exact identifiers and field placement must reuse current contracts wherever possible.

## Architecture and approved simplifications

- Keep the production engine, working-memory facts, node renderer, canonical history, and replay mechanisms.
- In the agent version, instructional conditions compete through productions. The winning production invokes the selected primitive in its THEN.
- In the student version, a production invokes a menu primitive with predefined options in its THEN. A subsequent production matches the selected option and invokes the instructional primitive. The button press is a selection event, not a scored answer.
- Both versions use the same primitive implementation for the same instructional output. There is no extra production layer just to realize a selected move.
- Load only the selection productions belonging to the authored version. No authority evaluator, runtime switching, or choice driver is included. A fixed sequence of choices remains deferred.
- Eligibility and target selection belong to productions and existing derived facts. Do not add a separate eligibility service or duplicate move catalog.
- Extend existing history and replay state only as needed. Do not create a separate durable subsystem or mandatory record for assessment, request, preparation, and presentation.
- Reuse existing event, decision, transition, target, and node identities. Do not prescribe an additional instruction-request identity when the existing identities suffice.
- Save the logit-change vector with existing expectation/KC identities in the response record. Reuse scores, context, and versions already recorded; do not duplicate bounded inputs, before/after scores, or full context solely for this feature.
- Use existing facts, productions, and page state to represent pending interaction. Do not introduce another interaction state machine.
- Keep initial instructions consistent with the existing AutoTutor opening. No fabricated response is needed to initialize a lesson.
- Remove the agreed pre-canonical support branches coherently during implementation. This does not authorize deletion of learner histories or a destructive migration.

## Initial instructional primitives

Implement all four composite outputs and include the existing AutoTutor response primitive in the initial set. A composite is one primitive invocation, with shared rendering and generation helpers where appropriate.

| Instructional primitive | Ordered output | Initial fixed assistance guess |
| --- | --- | --- |
| Question | Question | 0.00 |
| Explanation and question | Explanation, then question | 0.33 |
| Rich content and question | Rich content, then question | 0.67 |
| Explanation, rich content, and question | Explanation, then rich content, then question | 1.00 |
| AutoTutor response | Existing production-selected AutoTutor response, including its applicable acknowledgement, feedback, scaffolding, and elicitation | 0.50 |

These numbers are provisional hard-coded constants on a 0-1 scale, not calibrated estimates or claims about relative instructional effectiveness. They are not inputs to the initial passive probability calculation. Their tuning is not a prerequisite for coding.

Rich content means material such as a worked example, table, image, or figure. It is not restricted to an image. Use the existing SPARC node/rendering contracts for the selected form and extend them coherently where necessary. A primitive must produce the requested supported form; it cannot silently replace a failed figure or example with unrelated text. Questions come last in the four composites.

The primitive receives the target and instructional context bound by the firing production, including the learner evidence and preceding instruction already available. It returns the corresponding nodes through the existing runtime contract. It does not independently decide whether the student or agent has authority, choose a different target, or run a second instructional controller.

### How AutoTutor fits

The existing AutoTutor response belongs beside the four composites. Reuse its existing generation action, move definitions, and node construction. Pump, prompt, hint, assertion, and other existing move distinctions remain production-selected parameters of that response path; this project does not recreate them as a separate tutor engine.

For a student request for an AutoTutor response, the applicable selection production supplies a valid existing AutoTutor move and target from the available facts. For an agent-selected response, the instructional production supplies that decision directly. Both invoke the existing response primitive. Existing action/snapshot checks must support the later selection event while retaining its connection to the original response evidence; do not rescore the answer to manufacture a matching snapshot.

An AutoTutor invocation produces its selected response. Choosing it does not switch the whole lesson into an agent-selected version. At the next applicable choice boundary, the student version offers its menu again. AutoTutor's own response content remains intact; no generic wrapper adds another feedback message or another question to it.

The menu primitive and next-target action are control actions, not additional composite instructional outputs. The menu displays the options supplied by its production and returns the selected option. The next-target action updates the active target through the existing target machinery; subsequent productions determine instruction there.

## Selection, feedback, and stopping

The initial student menu exposes the applicable instructional choices above and a next-target choice. The offering production supplies their bindings and order. Availability follows actual prerequisites, such as having a usable target and the context required by an AutoTutor response. Do not introduce a separate policy that silently removes choices according to the passive probability.

Advancing to the next target is a student choice. It is not a question, does not assess knowledge, and does not wait for the current target to satisfy the agent's progression conditions. Reuse existing target identities and graph/order information, but do not reuse an unfinished-only candidate filter for student progression or continued practice. Already completed targets remain usable in the student version.

| Situation | Student-selected version | Agent-selected version |
| --- | --- | --- |
| Opening | Use existing opening instruction, followed by student selection at the applicable boundary. | Use existing opening instruction and agent productions. |
| A question is answered | Complete the node's own response handling and any feedback, then offer the menu when that node finishes. | Complete the node's own response handling and any feedback, then allow the applicable selection productions to run. |
| A drill/test node provides feedback | Show its built-in feedback before continuing. The selected instructional output supplies the next question. | Show its built-in feedback before the next selected instruction. |
| A test-only node provides no feedback | Proceed directly to the menu. Do not invent a feedback step. | Proceed directly to the next production-selected action. |
| Learner selects next target | Advance independently of automatic mastery/progression gates, then continue through the student's productions. | Agent progression remains governed by instructional productions. |
| All expectations are fully done | Continue offering usable practice choices. Completion does not terminate the lesson or disable practice. | No unfinished target remains selectable, so the instructional loop naturally stops. |
| Learner leaves | Use existing navigation back to the main menu. | Use existing navigation. |

Feedback belongs to the node that owns the submitted response. Preserve its existing feedback and continuation behavior. There is no universal feedback primitive, extra AI feedback request, or new acknowledgement screen inserted between every answer and the next action. The menu itself is never evaluated as an instructional question.

The agent's natural stop is a valid no-work outcome, not an error, an instruction to retry indefinitely, or an irreversible lesson closure. The student version remains usable after all expectations are fully done and ends when the learner leaves for the main menu. Do not use mastery or an AutoTutor turn limit to lock student response controls. Runtime protection against a faulty production loop remains distinct from pedagogical completion.

## Flow

```mermaid
flowchart TD
    O[Existing opening instruction] --> R[Learner answers instructional node]
    R --> E[Existing response evaluation and node-owned feedback]
    E -.-> H[Save expectation logit changes in response history]
    H --> P[Probability function reads history]
    E --> A[Agent version productions]
    E --> S[Student version menu production]
    A -->|Move and target selected| I[Shared instructional primitive]
    A -->|No unfinished targets remain| Z[Natural stop]
    S --> M[Menu with production-defined options]
    M --> C[Selection production]
    C -->|Instructional choice| I
    C -->|Next target| T[Update active target]
    T --> S
    I --> R
    M -->|Existing main-menu navigation| X[Leave lesson]
```

This diagram overlays two separate authored versions, not a runtime authority decision. Each node completes its own feedback/continuation behavior before the next selection boundary. The passive model has no arrow back to instruction. An ordinary exercise without AI expectation updates does not fabricate an AI observation merely to populate the model.

## Common description of eligible instruction

An instructional choice consists of a registered primitive, target, and its required arguments/context. Reuse the existing move definitions, instructional decisions, and production action contracts for that description. The student menu is one presentation of production-defined choices; agent production competition is another way to select an invocation.

The common description does not imply identical IF conditions. Agent rules use instructional facts and automatic target preferences. Student selection rules match a current offered option. Student advancement must not inherit the agent's mastery gate. Different target bindings may require different productions; do not add a second registry merely to describe those bindings.

The menu's THEN options bind to permitted primitive invocations or the next-target action. Labels are display text, not executable instructions. Accept a selection only if it matches an option in the currently pending menu; a stale click or modified payload cannot select an arbitrary target or primitive. Reuse existing node/event identity to link the selection to that menu.

Existing `instructional.candidate` facts describe targets. Keep that meaning; do not reinterpret them as a duplicate catalog of menu options. Use shared production helpers for genuinely common prerequisites, while preserving the intentional differences between the two versions.

## Initial passive probability calculation

Keep the current AI expectation-scoring behavior. For each expectation updated by an accepted evaluation, compute the difference between the new and old logits using natural logarithms:

```text
bounded(p) = min(0.9999, max(0.0001, p))
logit(p) = ln(p / (1 - p))
delta = logit(bounded(new)) - logit(bounded(old))

response history stores the delta vector with existing expectation/KC identities
z = sum of the relevant deltas supplied from history
probability = 1 / (1 + exp(-z))
```

Only the logit calculation uses the bounds. Preserve the original expectation values and their current meaning. Validate the existing numerical input contract; bounding valid endpoint values is not a repair for malformed input.

The existing response history is the source of truth. There is no stored accumulator, independently initialized model state, extra scored-practice event, separate collection, fitted gain, assistance coefficient, or required prediction snapshot. The probability function sums the relevant history using existing learner, model-target, and context scope. An empty sum gives probability 0.5 by calculation.

The history adapter and probability context must expose these deltas for both live and resumed histories. Existing correctness/outcome fields retain their meaning; do not put a logit delta in a correctness field to pass an outcome-only reader. No model term or rule consumes the resulting probability to change instruction in this first implementation.

This feature is complete when the intended changes are recorded once, reach the probability function, and produce the same calculation from the same history. Predictive calibration and integration with instructional decisions are later work.

## Events and durability using existing mechanisms

There are two relevant interaction inputs: an instructional answer and a menu selection. A selection does not cause another assessment of the preceding answer. Output nodes and pending menu state use existing SPARC transitions and replay. These requirements extend those mechanisms; they do not establish separate workflow stages or a general transaction framework.

| Existing boundary to extend | Required behavior |
| --- | --- |
| Response acceptance/history | Save accepted expectation changes and their delta vector together. A later menu or content-generation retry must not duplicate that observation. |
| Page state and replay | Retain the current offered options and restore the same menu after reload. Retain accepted generated nodes and restore them without regeneration. Store only context not already recoverable from existing state/history. |
| Selection acceptance | Accept at most one selection from a given pending menu. Repeated clicks and conflicting concurrent selections cannot create two accepted instructional decisions. |
| Primitive invocation/output | Preserve the accepted selection during a failed generation attempt. Retry under the existing decision/event identity. Accept at most one output for that invocation. |
| Resume | Restore the same authored version, current target, pending interaction, and accepted output. Do not re-evaluate a response or silently switch selection versions. |
| Failure | Surface the failure at its existing owner. Do not substitute another primitive, choose for the student, or generate replacement model evidence. |

Use existing event/decision/transition identities for duplicate handling, scoped to the learner and attempt. Identical retries return the accepted result; conflicting reuse of the same identity fails explicitly. Client-side button disabling alone is insufficient.

The app-owned history writer currently has worksheet-specific duplicate handling; general SPARC replay does not by itself guarantee these properties. Extend the relevant writer and readers coherently without copying worksheet-only metadata into dialogue records. Reuse current canonical payloads and record an additional field only when an identified durability requirement cannot otherwise be met.

Generated, persisted, and displayed are distinct evidence claims, but that distinction does not require new presentation records or a presentation-tracking subsystem for this project. Use existing rendering/history instrumentation where present. A stored output is not proof that a learner read it.

## Where the code changes belong

The following mapping comes from source inspection, not runtime verification. Paths are relative to the MoFaCTS repository; the SPARC filenames in the first column are under `learning-components/units/sparcsession/` unless otherwise stated.

| Owner | Change |
| --- | --- |
| `sparcProductionRuleEvaluator.ts` | Preserve the production engine and registered asynchronous action mechanism. |
| `sparcAutoTutorRuleRuntime.ts` | Remove the assumption that every accepted response must immediately evaluate and generate exactly once. Support a pending menu, a later selection invoking a primitive, and an agent no-work outcome. Keep existing AI evaluation/generation behavior for the existing response path. |
| `sparcProgressiveScaffoldingRules.ts`, `sparcInstructionalControl.ts`, adapter registration | Provide the two selection rule sets through existing configuration. Keep target/move decisions in productions. Do not add an authority controller. |
| `sparcInstructionalCandidates.ts` and existing target helpers | Preserve the agent's unfinished-target logic where applicable. Supply student target bindings that permit advancement and practice of completed targets. |
| `sparcMoveDefinitions.ts`, generation helpers, `sparcDialogueTurnNodes.ts` | Reuse AutoTutor generation; implement the four composite primitives through shared component helpers, ordered nodes, and existing prompt/output validation. Put the provisional assistance constant with the owning primitive. |
| `sparcTrialDisplayRuntimeBridge.ts`, `SparcSessionUnitEngine.ts` | Distinguish choice input from instructional answers and connect both to the applicable productions. Preserve node-owned feedback and continuation. |
| `sparcControllerDerivedFacts.ts` and completion rules | Make no-target agent stopping valid and prevent fully-done state from terminating student practice. Trace existing completion consumers before changing stored semantics. |
| `sparcLearnerResponseScoring.ts` boundary; canonical response history | Derive the delta vector from accepted before/after expectation values without changing AI scoring. Store it with the response. |
| `learning-components/runtime/modelPracticeHistoryExchange.ts`, `learning-components/models/adaptive-logistic/probabilityCalculation.ts` | Carry the relevant history deltas into the probability function. No separate accumulated state or model-update event. |
| `sparcStateReplay.ts`; app `sparcRuntimeState.ts`, `sparcAutoTutorRuleCommit.ts` | Reuse transitions/replay to restore pending choices and accepted content; prevent repeated effects on resume. |
| `mofacts/server/methods/analyticsMethods.ts` and canonical history validation | Extend authorized history acceptance and duplicate/conflict handling where required. Keep pure computation in learning components. |
| `mofacts/client/views/experiment/svelte/components/SparcNode.svelte` and existing node contracts | Render menu choices and composite content with current UI conventions. Preserve keyboard use, focus, semantic labels, and announcements. |
| Pre-canonical branches in `sparcInstructionalControl.ts` and `sparcAutoTutorRuleRuntime.ts` | Remove the agreed obsolete support and dependent tests/docs without deleting stored histories. Retain the current canonical path. |

Before introducing a field or identifier, search the owning and adjacent modules and, for authored contracts, `C:\dev\mofacts_config`. Update app-owned upload validation/schema and dependent content contracts together. The config repository remains passive storage. The existing AutoTutor Confidence Interval lesson is a practical initial fixture; choosing a different reference lesson is not a new architecture prerequisite.

## Acceptance and verification

1. Each of the four composites produces the specified order, with its question last; rich content includes the supported example/table/image/figure forms. AutoTutor uses its existing response primitive without duplicate feedback or an appended generic question.
2. Equivalent student and agent decisions invoke the same primitive with the same target/context. Each version loads only its own selection productions; no choice driver or authority switch exists.
3. The menu shows its production's bound options. Selection is never scored as an answer. A student can move to another target before mastering the current one.
4. A feedback-bearing node completes its built-in feedback before continuation. A test-only node reaches the menu directly. No extra feedback stage is inserted.
5. With all expectations fully done, the agent has a valid natural stop and the student can continue practice until leaving through existing main-menu navigation.
6. A change from 0.50 to 0.75 gives approximately +1.098612; the reverse gives -1.098612; unchanged values give zero. Source endpoints use the specified bounds without altering stored expectation values. Empty history yields 0.5.
7. The probability function receives only the relevant accepted deltas and gives the same result from live and reloaded history. No separately persisted total exists, and instruction never reads this new prediction.
8. Adding the passive calculation leaves existing AI requests/scoring and agent instructional choices unchanged. Separately verify the explicitly requested progression/stopping changes in the project versions.
9. Double submission, repeated clicks, stale menus, concurrent choices, uncertain writes, reload, and failed generation produce no duplicated accepted observation or instructional action. Resume restores accepted content and pending choice bindings.
10. Current canonical histories remain supported. Removal of pre-canonical support fails explicitly for unsupported histories; no destructive data operation is part of the work.

For implementation, run full app typecheck and lint; regenerate and inspect schemas when authored contracts change. Use existing pure component tests for arithmetic, rules, and replay. Persistence and Meteor integration require a supported environment; each `npm run test:ci` invocation requires fresh explicit authorization. Rendered UI verification must cover the menu and feedback sequences, not just generated data. No Docker build, deployment, or data migration is included.

Review authorization and the security-surface contract if history methods change. Preserve authored/interface language distinctions and menu accessibility. Update concise public authoring docs and this wiki specification as the implementation becomes verified. Report source inspection, tests, rendering, and deployment as distinct evidence levels.

## Implementation sequence

1. Add the history-based passive calculation end to end: accepted expectation difference, response history, history projection, probability function, and verification that existing scoring/selection are unchanged.
2. Add the four composites beside the existing AutoTutor response primitive, reusing generation/rendering helpers and fixed assistance guesses.
3. Add the menu and selection-event path with separate student/agent rule sets. Implement student next-target choice, node-owned feedback continuation, and the distinct stopping behavior. Extend existing history/replay and duplicate handling as part of this integration.
4. Complete cross-boundary retry/resume and rendered verification, remove the agreed pre-canonical support, and update schemas/content contracts/documentation where affected.

The catalog, initial assistance placeholders, progression, feedback ownership, stopping behavior, passive model, and simplifications are settled for this scope. Exact rule IDs, field placement, output-schema wiring, and target-helper changes are engineering details to resolve against current code, not additional user-facing choices. Future switching, a fixed-sequence driver, and instructional use of the passive probability remain deferred.
