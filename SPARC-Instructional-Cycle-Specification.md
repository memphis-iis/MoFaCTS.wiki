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

## Coding plan

**Plan status:** Ready to guide implementation; no application changes or implementation tests have been performed as part of writing this plan. The specification was committed and pushed before this plan was added, at wiki commit `cd9ab0e6270e39957405474592cb72cd568005b4`.

Implement the following five steps in order. Each step must leave its touched contracts coherent and pass its applicable checks before the next step builds on it. The checks in step 5 combine the completed paths; they do not defer unit, persistence, or schema verification from the step that changes them. Commit boundaries should follow working changes, not split a writer from its required reader or publish a lesson before its runtime is available.

| Step | Deliverable | Depends on | Completion evidence |
| --- | --- | --- | --- |
| 1 | Passive expectation-logit calculation connected to durable response history | Existing AI scoring and canonical history | Recorded deltas reach the probability function live and after reload; current scoring and selection are unchanged. |
| 2 | Four composite instructional primitives beside the existing AutoTutor response | Existing action, generation, and node contracts | Each registered primitive produces valid ordered nodes; both selection routes can use the same invocation contract. |
| 3 | Complete student-selected and agent-selected instructional cycles | Steps 1 and 2 | Menu events, node feedback, next-target choice, stopping, persistence, and resume work together. |
| 4 | Authored lesson versions, canonical-path cleanup, and documentation | Step 3 | Both reference versions load through app validation; obsolete support is removed without losing the current canonical path. |
| 5 | Integrated acceptance review | Steps 1-4 and their passing checks | All acceptance scenarios have explicit results, including rendered behavior and supported persistence verification. |

### Step 1: Connect the passive calculation from response to history to probability

Start with a bounded trace of the actual writer and reader chain. Confirm where the accepted expectation values are available, which existing identities scope a response and its targets, how history reaches the model on submission and resume, and which probability values are consumed by current selection. Resolve concrete field placement in the existing SPARC history extension before editing. Search adjacent code and config contracts for an existing equivalent; do not add a new name for the same concept.

**Primary owners:** `sparcAutoTutorRuleRuntime.ts`, `sparcLearnerResponseScoring.ts`, `sparcSessionContracts.ts`, `sparcStateTransitionHistory.ts`, and `sparcModelHistoryExchange.ts`; `learning-components/runtime/historyEnvelope.ts`, `modelPracticeHistoryExchange.ts`, and model identity contracts; `learning-components/models/adaptive-logistic/probabilityCalculation.ts`; the app commit/history-loading services and `mofacts/server/methods/analyticsMethods.ts` where acceptance changes are needed.

1. Derive the bounded logit differences from accepted before/after expectation values. Keep the existing AI request, response interpretation, and expectation updates unchanged. Compute the vector locally in the learning component.
2. Extend the existing canonical response record with that vector and its existing expectation/KC bindings. Make the history type, validation, serialization, writer, and reader agree. Preserve current records that legitimately predate this optional observation: no fabricated historical deltas and no data backfill.
3. Trace and extend the history projection end to end. Current dialogue transition records do not automatically qualify as scored practice records. Give their recorded deltas an explicit supported route through existing history/model interfaces without inventing correctness, creating another scored-practice event, or copying records to a second store. A response may update multiple expectations; project each contribution using its own existing target identity, rather than attributing the whole vector to the selected instructional target.
4. Expose the relevant deltas to the probability function and evaluate the agreed sum-only function on accepted history. Connect both the live and resumed paths. Keep this result passive: do not replace the active probability function, write it into scheduling estimates, or feed it into production conditions. Use existing computation/query interfaces; add no model service or server computation method.
5. Ensure retries cannot accept the same response contribution twice. Reuse existing scoped source-event/transition identities at the history acceptance boundary. Add only the supporting uniqueness/query changes that this contract requires, and retain authorization and conflicting-write checks. Do not rely solely on an in-memory set or UI disabling.

**Verify before moving on:** arithmetic including bounds, decreasing inputs, unchanged values, empty history, and invalid values; multiple expectations and exclusion of unrelated learner/target history; one accepted observation across retries; identical live/reloaded results; unchanged AI requests and instructional decisions. Extend the existing history-exchange, SPARC state-transition/runtime, and server history tests as appropriate. Verify the actual probability-function input, not just the helper's numerical output.

**Done when:** one existing response record carries the required model input, the probability function actually receives it, and the existing instruction path has no dependency on the passive result. No accumulator, additional record stream, or prediction UI exists.

### Step 2: Implement the shared instructional primitives

**Primary owners:** `sparcMoveDefinitions.ts`, the existing action registration/runtime and utterance request contracts, `sparcDialogueTurnNodes.ts`, `learning-components/trial-displays/sparc/` node contracts, and app `sparcControllerDialogueOpenRouter.ts` and `SparcNode.svelte` where generation/rendering need extending.

1. Map the five instructional entries in this specification onto the existing registry/action contracts. Retain the AutoTutor response action and its move definitions. Register each of the four new composites as one primitive, reusing component helpers rather than duplicating four generation pipelines.
2. Define each invocation's required target/context and each component's accepted node/output schema. Resolve actual existing types and names here; do not add a second move-description registry. Keep pedagogical composition in learning components and app rendering/external-call ownership in the app.
3. Implement question, explanation, and rich-content construction using current providers and rendering capabilities. Cover worked examples, tables, images, and figures with supported representations. Preserve existing output sanitization and content validation. Do not install a new dependency or introduce a separate asset-generation service by assumption.
4. Assemble the four exact component sequences and attach the provisional assistance constant at the owning primitive. Retain the question node's existing answer/feedback behavior. AutoTutor retains its own response content and receives no added generic question or feedback wrapper.
5. Connect generated content to existing node identities, transitions, and replay. Validate the complete selected output before accepting it as the turn. Keep a generation failure explicit and retain the selected decision for retry; no substitute primitive or partially accepted composite.

**Verify before moving on:** valid output and deterministic component order for each primitive; required context and malformed-output rejection; representative rendering of all rich-content forms; preservation of AutoTutor output; and shared action invocation for identical move/target/parameters. Extend existing move-definition, dialogue-node, semantic-node, provider-contract, and runtime tests where they own these checks. Use deterministic provider substitutes in tests, not in runtime behavior.

**Done when:** all five instructional primitives are callable through the existing production action mechanism and have coherent generation, node, and replay contracts. No new authored learner workflow is exposed with unfinished event handling.

### Step 3: Connect the two complete selection cycles

This is one integrated feature step because offering a menu without safe selection, feedback continuation, and resume would leave broken wiring. Use focused internal changes as needed, but complete the whole path before treating the student version as usable.

**Primary owners:** `sparcAutoTutorRuleRuntime.ts`, `sparcProgressiveScaffoldingRules.ts`, `sparcInstructionalControl.ts`, adapter registration, `sparcInstructionalCandidates.ts`, `sparcControllerDerivedFacts.ts`, `sparcTrialDisplayRuntimeBridge.ts`, `SparcSessionUnitEngine.ts`, and `sparcStateReplay.ts`; app `sparcAutoTutorRuleCommit.ts`, `sparcRuntimeState.ts`, node event/rendering code, and the existing authorized history writer.

1. Extend event-specific execution results within the existing contracts. A response may complete with a pending menu; a selection may generate instruction without reevaluating the preceding answer; an agent with no unfinished target may complete without generating another move. Retain strict validation of the action/decision/target actually invoked rather than simply relaxing all existing checks.
2. Implement the menu primitive with production-supplied ordered options. Store its pending state using existing facts, nodes, and transitions. Translate the button event separately from an instructional answer, and bind it to the current offered option.
3. Register separate student and agent selection rule sets using existing authored configuration. Student selection productions and agent instructional productions call the same primitives. Resolve AutoTutor's selected move through productions using the retained evidence; selecting AutoTutor never changes the loaded version.
4. Implement the next-target option with existing target identities and graph/order information. Remove automatic mastery gates from the student action and permit continued practice of completed targets. Resolve a choice against the menu's retained binding so a delayed click cannot advance elsewhere. Keep agent target eligibility governed by its own productions.
5. Connect selection boundaries to the owning node's existing continuation. Feedback-bearing nodes finish their feedback before the next menu/action; test-only nodes continue immediately. Preserve the existing opening and main-menu navigation. Do not score button presses or insert a universal feedback step.
6. Implement the specified stopping distinction. No selectable unfinished target is a valid agent stop. Student menus remain usable after full completion; do not let completion summaries or read-only response flags disable continued practice. Trace app progress/resume consumers so a changed production is not overridden elsewhere.
7. Complete menu consumption and output acceptance through the same history owner established in step 1. Competing selections from one menu must contend on one acceptance identity, even when their button event IDs differ. Reuse existing decision/event/transition identity for subsequent output acceptance. Restore pending menus and accepted content on reload, and retry failed generation without another assessment or accepted choice.
8. Preserve keyboard operation, focus, labels, and announcements. Reject stale or tampered options at the owning boundary, retain server authorization, and update the security-surface contract if the server interface changes. Keep data access bounded and use the required supporting index rather than broad history scans.

**Verify before moving on:** first menu and every option; both versions invoking the same primitive; early next-target selection; feedback and no-feedback nodes; completed-target practice; agent natural stopping; AutoTutor selection without a version switch; duplicate response, double click, stale menu, concurrent different choices, failed generation, uncertain history write, and reload at each existing acceptance boundary. Include the app service and server boundary in verification, not just the production evaluator.

**Done when:** both versions execute complete loops with the specified feedback and stopping behavior, and pending choices/accepted outputs survive retries and resume without duplicate effects. No authority evaluator, fixed-sequence driver, second state machine, or compatibility fallback was added.

### Step 4: Finish authoring contracts, canonical cleanup, and documentation

**Primary owners:** app SPARC authoring validation/schema and registry; the two identified pre-canonical support branches and their readers/tests; `C:\dev\mofacts_config\AutoTutor Confidence Interval`; concise application docs and this wiki page.

1. Prepare distinct student-selected and agent-selected reference lesson versions using the existing Confidence Interval content and shared targets. Keep the current working lesson available as the regression reference; do not overwrite it with a different selection behavior. Put authored content in the existing config repository, not a new runtime component or manifest system.
2. Make version registration, authored options, primitive references, node schemas, and app-owned upload validation agree. Regenerate schemas when their source contracts change and inspect the resulting diffs. Validate by exercising MoFaCTS upload/load boundaries; do not turn passive config storage into a validation service.
3. Remove the agreed pre-canonical branches in `sparcInstructionalControl.ts` and `sparcAutoTutorRuleRuntime.ts`, together with obsolete dependent code/tests/docs. Trace their consumers before deletion and perform removal alongside the affected earlier step if that avoids temporarily extending obsolete code. Keep current canonical histories readable; unsupported pre-canonical histories fail explicitly. No destructive migration or historical record rewrite is part of this step.
4. Document the two authored versions, five instructional primitives, production-bound menu options, next-target behavior, feedback ownership, stopping/resume behavior, and the passive history field. Put concise contributor/authoring contracts in the app docs and detailed explanation here. Update AGENTS.md only if an actual workflow or ownership rule changes.

**Verify before moving on:** both reference versions load with only their intended selection productions; unknown primitives/options fail at the app boundary; generated schema diffs match intended changes; existing canonical examples replay; obsolete support references are removed; and current AutoTutor regression behavior is retained except for the explicitly scoped new-version behavior.

**Done when:** the implementation can be exercised from real authored content, its public contracts are documented, and removed legacy support has no hidden remaining callers. App and dependent content changes must be delivered in compatible order; do not publish content requiring unavailable runtime capabilities.

### Step 5: Verify the complete instructional cycle and hand off

Use the ten acceptance scenarios above as the final checklist. Record results in this section when implementation occurs rather than creating another evolving specification or local-only ledger. At present all implementation results are pending.

| Verification | Required evidence and execution boundary |
| --- | --- |
| TypeScript and lint | Run `npm run typecheck` and `npm run lint` from `C:\dev\MoFaCTS\mofacts` for each completed code step with applicable changes. No per-file typecheck substitute. |
| Pure SPARC rules/runtime | The existing runner is `node scripts/sparcAutoTutorRules.test.cjs --include-general-rules` from `mofacts/`. Extend its suite list for relevant pure tests if necessary using the existing loader; it currently covers a subset, not all SPARC tests. Do not add a new test framework. |
| History/model arithmetic and replay | Exercise the appropriate existing pure tests and the complete live/reload adapter path. A numerical helper test alone is insufficient. Ensure added tests are included in an actual runner. |
| Schema and authored contracts | Run `npm run generate:schemas` when required, inspect generated diffs, and verify both lesson versions through app-owned validation. |
| Persistence and Meteor integration | Use CI or another supported Meteor test environment for authorization, duplicates, competing choices, and resume. Each `npm run test:ci` invocation needs fresh explicit authorization. Pure tests are not database-concurrency proof. |
| Rendered learner behavior | Exercise both versions, all five primitives, rich-content forms, feedback/no-feedback continuation, early next-target selection, full-completion behavior, keyboard use, and reload. Distinguish generated nodes from observed presentation. |
| Regression | Compare the existing AutoTutor reference before/after the passive-model addition and confirm unchanged AI scoring and instructional selection. Separately check the intentional behavior of the new versions. |
| Final change review | Check diffs for duplicate state/catalogs, unneeded services, silent substitutes, leaked learner data, accidental generated files, and unapproved dependencies. Confirm only intended files changed. |

Required failures block staging/commit/push unless the user explicitly accepts the reported failure and risk. If a supported integration or rendered check cannot run, identify it and retain that incomplete status; do not claim complete delivery from source inspection. No production data, deployment, Docker build, or release-confidence claim is needed for this plan.

At handoff, report implemented steps, exact checks and results, any remaining integration or rendering gap, compatibility/documentation impact, and unrelated changes preserved. The present request authorizes committing and pushing this specification and plan; it does not itself execute the coding steps or authorize future code publication/deployment.

The catalog, assistance placeholders, progression, feedback ownership, stopping behavior, passive model, and simplifications remain settled. Exact field placement and function/rule identifiers are resolved within the owning implementation step using current code. Future switching, a fixed-sequence driver, and instructional use of the passive probability remain deferred.
