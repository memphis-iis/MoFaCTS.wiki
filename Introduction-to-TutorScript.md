# Introduction to TutorScript

**TutorScript makes teaching decisions explicit:** production rules determine which instructional moves are eligible, learner models or student choice select the next move, and AI generates the instruction.

TutorScript is the JSON representation of instructional productions and the documents they act on. A production states **when an instructional action is applicable** and **what happens when that production is selected**. The tutor matches those conditions against learner evidence and instructional state, selects an eligible production, and executes its actions.

The language supports both authored exercises and runtime-controlled dialogue. In an authored exercise, rules can recognize an answer, supply feedback, and record practice. In categorized SPARC dialogue, the lesson supplies learning targets and selects a policy; that policy supplies the productions that choose and realize instruction. The same condition-and-effect language expresses both kinds of teaching.

[The instructional-cycle figure](images/workflows/tutorscript-instructional-cycle.svg) illustrates a categorized lesson configured with a starting KC, including multiple-choice, cloze, and true/false examples. Its learner-answer panels reproduce the complete question for comparison. [PDF version](images/workflows/tutorscript-instructional-cycle.pdf).

## On this page

- [What TutorScript does](#what-tutorscript-does)
- [How the system selects a production](#how-the-system-selects-a-production)
- [Agent selection and student selection](#agent-selection-and-student-selection)
- [A production written in TutorScript](#a-production-written-in-tutorscript)
- [What the selected production can create or change](#what-the-selected-production-can-create-or-change)
- [State, evidence, and continuity](#state-evidence-and-continuity)
- [Language reference](#language-reference)
- [Special conditions and retained mechanisms](#special-conditions-and-retained-mechanisms)

## What TutorScript does

Three objects have different jobs:

| Object | Job |
| --- | --- |
| Production | Defines eligibility in `when`, optional additional checks in `tests`, and effects in `then`. |
| Primitive action | Performs an operation requested by a selected production, such as evaluation, feedback, instruction generation, or navigation. |
| Document node | Represents something the learner can see or interact with, such as text, a figure-bearing tutor message, a question, or a button. |

A production is not itself a primitive. Its `then` can update facts and invoke a registered action. An instructional action can compose several primitives into one move. A language model realizes the selected instruction; it does not replace the production's eligibility conditions or the selection mechanism.

For ordinary authored exercises, `display.productionRules` contains the executable rules. For the current SPARC AutoTutor policies, the runtime builds those same TutorScript rule objects from the selected policy. Authors select the controller and supply target content; they must not copy the runtime-owned rules into the lesson's `productionRules`. The [worked production examples](AutoTutor-Prompt-Production-Rule) show these generated objects.

## How the system selects a production

The categorized dialogue cycle connects assessment, feedback, selection, and instruction:

```mermaid
flowchart TD
    A[Initial document load] --> F[Establish target and eligible moves]
    B[Learner response] --> C[Save response and assess it]
    C --> D[Prepare feedback]
    C --> E[Update evidence and completion state]
    E -->|More instruction needed| F
    E -->|Learning criteria met| Z[Complete after pending feedback]
    F --> G{Configured selection policy}
    G -->|Agent| H[Sample an eligible move]
    G -->|Student| I[Show choice menu after feedback]
    I --> J[Match the learner's choice]
    H --> K[Save selected decision and compose instruction]
    J --> K
    D --> L[Present saved feedback before new instruction]
    K --> L
    L --> B
```

An assessment belongs to a particular submitted answer. Conditions bind its event identity so a production cannot use an unrelated earlier assessment. On the agent path, move selection and generation can overlap feedback preparation after assessment is saved; the cycle still waits for saved feedback before displaying instruction. The student menu follows feedback. Initial document load starts instruction without requiring an earlier learner answer.

**Target eligibility comes before competition among instructional moves.** The active target is retained while its cycle remains eligible. At a target boundary, candidate facts express which expectation is highest-ranked under the target policy. An eligible misconception can interrupt an expectation cycle under explicit production conditions. The competing move activations must all refer to one target; the selector rejects a competition spanning different targets.

Target progression follows the lesson's configuration. With `sparcsession.startingKC`, upload saves a maximum-relationship path beginning at that KC, and later target selection scans the path for the first KC below the coverage criterion. Incidental credit can therefore skip an already covered KC. Without that setting, graph centrality and the relationship to the preceding KC contribute to target ranking. Active-cycle and misconception conditions still govern whether a target changes. The [target-progression reference](SPARC-Instructional-Cycle-Specification#target-progression) gives the complete rules.

A matching rule plus its bound values is an *activation*. The engine selects an activation, executes its effects, updates the facts, and matches again. Completed activations are not repeated within that execution. This is how evaluation, feedback, and instruction form a sequence without being one large procedural rule.

## Agent selection and student selection

### Agent selection

The categorized agent compares the assistance of each eligible move with the learner's estimated knowledge of the selected target. A move is more useful when that combination puts expected success close to the policy's instructional target. Boltzmann selection converts those utilities into probabilities, allowing the tutor to sample among eligible alternatives.

The [move-selection reference](SPARC-Instructional-Cycle-Specification#instructional-moves-and-assistance) gives the equation, assistance values, learner-estimate floor, and policy parameters. Selection temperature controls randomness in the teaching decision; it is separate from the language model's wording temperature. Strict deterministic execution is a separate mechanism described below.

### Student selection

The student version uses the same evaluated evidence, target facts, and instructional primitives, but it does not sample the offered move using Boltzmann probabilities. A menu production invokes `instruction.offer-menu` with predefined options in its `then`. The selected option generates a `choice-selected` event. A corresponding production matches that option and target and invokes the instruction.

The menu does not ask the learner to answer another subject-matter question. It asks which instructional move to take. Choosing an option reuses the accepted assessment; it is not scored as another answer. The runtime checks that the choice belongs to the outstanding menu.

The current dynamic menu offers Same KC or Next KC navigation, four instructional compositions (question; explanation and question; explanation with written comparison and question; explanation with visual support and question), and four response formats (text, fill-in-the-blank, multiple choice, and true/false). The four compositions and four formats yield 16 alternatives. KC navigation is separate from instructional composition. The two policies are separately configured; the runtime does not infer when the learner should take over authority.

## A production written in TutorScript

Consider a `model-rule` target: the learner needs to apply a principle and understand the relationship that explains it. One eligible production requests an explanation, written support, and a text-response question. Its conditions require the correct point in the instructional cycle, an eligible target with that category, and no accepted decision for the same event. If the agent selects it, its effects save the decision, record the selected action, start the target cycle, and invoke generation.

The corresponding student-choice production matches an offered option rather than entering a probability competition. Both use the same move contract. A visual-support move has a different action identity; a written-support move does not choose an image merely because its name contains `rich`.

The [worked production reference](AutoTutor-Prompt-Production-Rule) walks through the complete agent and student objects, including the conditions that bind the event and target together. The [language reference](#language-reference) below explains the reusable syntax.

## What the selected production can create or change

A categorized move requests a question alone, an explanation with a question, or an explanation and written or visual support followed by a question. Explanation and requested support are composed together. For a visual move, the saved brief guides media retrieval or generation; the subsequent question uses the completed explanation and actual support. The visible order is explanation, support, question. Only the question asks the learner to respond.

The instruction is one teaching move with separately addressed document nodes. Written examples, comparisons, tables, and visual support use the application's support framing, while explanation and question prose remain outside it. See [Questions and instructional support](SPARC-Instructional-Cycle-Specification#questions-and-instructional-support) for presentation and question requirements.

Productions can also classify a response, assert a fact, change addressed node state, write a message, record model practice, or grow the document. Atomic nodes represent individual objects; groups organize them; semantic exercise nodes compile into concrete controls, response mappings, and correctness rules. The [language reference](#language-reference) lists these constructs.

Figures are represented by the generated instruction and its saved asset reference and accessible description. TutorScript does not require a production to contain drawing code or image bytes. See [Images and video passages](SPARC-Instructional-Cycle-Specification#images-and-video-passages) for instructional use and [Shared instructional content library](Admin-Reference#shared-instructional-content-library) for curation.

## State, evidence, and continuity

Working-memory facts are the evidence available to productions. Some are authored givens; others describe an interface event, an assessment, the active target cycle, a saved decision, or the result of an action. `derivedFacts` names intermediate inferences that later productions can reuse. Facts and document nodes have different roles: a retained decision does not have to become a visible widget.

`initialState` supplies the document's authored baseline. Replay applies saved state transitions and document operations to that baseline. Stable page and node identities keep references meaningful across responses and reopening. `assert-fact` with persistence records durable facts; `identitySlots` controls replacement of facts with the same declared identity.

Categorized instruction saves the submitted answer, accepted assessment, decision, feedback, and completed instruction through durable checkpoints. Retry resumes from saved work and keeps the accepted choice. The [saving and resuming contract](SPARC-Instructional-Cycle-Specification#saving-answers-and-resuming-a-lesson) explains these boundaries.

The expectancy model draws on saved logit observations rather than a separately persisted accumulator. Expectations and triggered misconceptions supply evidence with opposite meanings: expectation coverage represents knowledge, while misconception support represents the incorrect belief. The competitive model uses the complement of misconception support. An untriggered misconception does not become an instructional target simply because it exists in the authored list.

The evaluator preserves prior target evidence when an update omits that target. It assesses the learner's contributions, with tutor messages as context; generated teaching is not automatically credited as learner knowledge. The particular scoring, floors, completion thresholds, and observation calculations remain policy contracts documented in the [instructional-cycle specification](SPARC-Instructional-Cycle-Specification).

For ordinary model-linked exercises, `model-practice` resolves a model target and records practice evidence. This is distinct from merely recording `credit` for a KC. The two mechanisms are not interchangeable. The syntax for model references is below; database ownership, history authorization, and general resume loading belong in the [Developer Reference Guide](Developer-Reference-Guide#history-first-resume-architecture).

## Language reference

The following is a reference to the current JSON language, not a package-upload tutorial. Node, page, and effect examples are fragments unless identified as complete production objects. The machine-readable [authoring catalog](https://github.com/memphis-iis/MoFaCTS/blob/main/learning-components/units/sparcsession/sparcAuthoringCatalog.ts) and [contract types](https://github.com/memphis-iis/MoFaCTS/blob/main/learning-components/units/sparcsession/sparcSessionContracts.ts) are the implementation sources; runtime actions have a broader contract than the visual author's palette.

### Documents and identity

SPARC TutorScript is a declarative document tree. Authors describe nodes, groups, layout intent, learner actions, and rules. The runtime renders and executes that document.

The enclosing `setspec.sparcPages[].pageId` is the single authored page identity. Runtime
derives the neutral `pageKey` used in state addresses from that `pageId`; authors
must not add a separate `display.pageKey`.

Top-level SPARC display fields commonly include:

| Field | Meaning |
|-------|---------|
| `schema` | Schema name: `tutorscript-sparc/2.0`; standalone delivery supplies it when omitted and rejects a different authored value |
| `unitType` | Author-facing kind of SPARC activity |
| `layout` | Document layout, zones, and frontiers |
| `nodes` | Authored document nodes |
| `behavior` | SAI response mapping and step structure |
| `initialState` | Authored baseline writes to addressed state cells before history replay |
| `workingMemoryFacts` | Initial facts available to rules |
| `productionRules` | Executable rule objects for authored-rule SPARC pages; omit for SPARC AutoTutor pages, whose selected controller policy supplies runtime-owned rules |
| `clusterTargets` | Cluster-index mappings to shared model-practice identities |
| `derivedFacts` | Fact-producing rules evaluated from working-memory conditions |
| `instructionalController` | Explicit adapter and policy selection for runtime-owned instructional control |
| `worksheet` | Fixed-question work and review durations and question-order randomization |
| `progressReporter` | Optional request for document or sidebar model-progress display |
| `response` | Scoring/evaluation metadata |

Package-level page selection is documented under [Stimulus Files](Stimulus-files-(content)). Nodes have stable ids:

```json
{
  "id": "node-intro-paragraph",
  "nodeType": "group",
  "groupType": "text-panel",
  "placement": {
    "region": "chapterFlowBox",
    "order": 1
  },
  "children": [
    {
      "id": "node-intro-text",
      "nodeType": "atomic",
      "atomType": "text-block",
      "value": "In April 1775, tensions between British troops and colonial militia turned into open fighting."
    }
  ]
}
```

Nodes come in three forms: **atomic** nodes are individual visible or interactive objects; **group** nodes contain children; **semantic** nodes express a complete exercise that the compiler expands into concrete controls, response intents, and rules. Stable IDs connect nodes to state, feedback, and history.

### Atomic nodes

Atomic nodes are single visible or interactive objects:

| Atom type | Purpose |
|-----------|---------|
| `html-block` | Sanitized rich HTML, including headings, emphasis, code, tables, images, iframes, OLI callouts, and diagnostics |
| `text-block` | Plain text output |
| `dialogue-utterance` | Learner or tutor message, with speaker, text, and optional turn/action/target metadata |
| `message-box` | Rule-addressed feedback, hint, success, or buggy-message target |
| `button` | Learner action button |
| `text-input` | Single-line learner text or numeric input |
| `dropdown` | Renderer-backed select-one input |
| `select` | Additional select-one form recognized by the SPARC trial-display bridge |
| `checkbox` | Boolean/select-many input |
| `panel-selector` | Compact tab row that shows one panel at a time |
| `skill-bar` | Static authored progress-style visual; it does not read adaptive model probabilities |
| `learning-progress` | Model-backed adaptive progress reporter, rendered inline when placed as a SPARC node |
| `operator` | Math/operator cell |
| `header-cell` | Table-like header cell |
| `text` | Inline plain text atom |

Use `html-block` for rich content and `dropdown` for new select-one content. The renderer also recognizes the `select` form.

The renderer also recognizes `fraction-box` and `fraction-input` atoms. Adjacent numerator/denominator fraction atoms are normalized into a `groupType: "fraction"` pair before rendering. The source catalog exposes the fraction authoring pattern as a group entry; editor UI can still show numerator and denominator cells inside that group.

### Groups

Groups are containers with child nodes. The current catalog includes renderer-supported groups and OLI-generated group patterns:

| Group type | Purpose |
|------------|---------|
| `section` | Page or document section |
| `dialogue-thread` | Ordered learner/tutor utterances |
| `multiple-choice` | Prompt, answer-list, choices, and feedback |
| `answer-list` | Vertical answer controls |
| `targeted-cata` | Select-many exercise |
| `checkbox-choice` | Checkbox plus label row |
| `dropdown-exercise` | Dropdown-list exercise |
| `dropdown-row` | Rich label plus dropdown |
| `text-input-exercise` | Text-input-list exercise |
| `text-input-row` | Single text-input answer row |
| `short-answer` | Stem, text input, submit button, and feedback |
| `choice-tabs` | Tabbed group showing one child panel |
| `fraction` | Numerator-over-denominator fraction group |
| `alternative-panel` | Panel content for tabbed or selector layouts |
| `oli-group` | Generic converted OLI group |

OLI-specific names such as `oli-example`, `oli-learnbydoing`, and `oli-didigetthis` identify purpose-labeled group variants. Converted OLI content uses the same SPARC document runtime.

### Semantic exercises

Semantic nodes expand before rendering. Current forms are:

| Semantic type | Expansion |
| --- | --- |
| `multiple-choice` | Prompt, answer list, button choices, and feedback |
| `select-many` | Select-many group with checkbox choices and submission feedback |
| `dropdown` | Dropdown exercise and answer rows |
| `text-input` | Text-input exercise and answer rows |
| `numeric-input` | Text-input exercise with numeric input mode |
| `short-answer` | Stem, text input, submit button, and feedback |

When an exercise supplies scoring/model metadata, its `clusterIndex` must resolve to the page's `clusterTargets`. The semantic compiler generates the matching response intents and executable correctness/model-practice rules. Do not maintain a second answer table.

Semantic multiple choice is the clean authoring form for multiple-choice questions:

```json
{
  "id": "node-mc-problem",
  "nodeType": "semantic",
  "semanticType": "multiple-choice",
  "clusterIndex": 0,
  "label": "Multiple choice",
  "feedbackNodeId": "node-mc-feedback-message",
  "prompt": {
    "id": "node-mc-question",
    "value": "Which event marked the beginning of open fighting in the American Revolution?"
  },
  "answerGroupId": "node-mc-answers",
  "choices": [
    {
      "id": "node-choice-lexington-concord",
      "label": "Lexington and Concord",
      "value": "Lexington and Concord",
      "correct": true
    },
    {
      "id": "node-choice-bunker-hill",
      "label": "Bunker Hill",
      "value": "Bunker Hill"
    }
  ]
}
```

At runtime, that semantic node is expanded into a group with a prompt, an answer-list group, button children, and an optional header feedback message box. The semantic object is the authored content; the expanded group is the execution/rendering detail.

Converter-generated groups use the same node language; conversion and import procedures belong in [Quick Start: Content Creation](Quick-Start-Content-Creation).

### Layout and glue

The catalog exposes layout fields that document validation and the renderer already understand:

| Field | Allowed values |
|-------|----------------|
| `scrollAxis` | `none`, `vertical` |
| `layoutMode` | `document`, `stack`, `columns`, `sidebar`, `tabs` |
| `visualPreset` | `assignment`, `chapter`, `section`, `practice-panel`, `feedback-panel`, `callout`, `control-panel` |
| `density` | `compact`, `comfortable`, `spacious` |
| `wideContent` | `constrain`, `reflow`, `shrink`, `stack` |
| `overflowX` | `clip`, `hidden`, `visible` |

Renderer glue is stored under `layout.glue.mode`. Current modes include:

`multiple-choice`, `answer-list`, `checkbox-list`, `dropdown-list`, `text-input-list`, `short-answer`, `inline-control`, `choice-tabs`, `intro-feedback`, `fill-in`, `term-column`, and `footer-actions`.

Layout glue selects concrete rendering behavior; use one of the supported modes rather than an arbitrary label.

Allowed values do not imply every combination is valid. Width constraints require a `wideContent` policy; `columns` and `sidebar` require `reflow` or `stack`. Document validation checks layout and node references before execution.

### Learner actions and production rules

SPARC behavior currently uses SAI-style response mapping:

```json
{
  "behavior": {
    "schema": "sparc-behavior/1.0",
    "orderPolicy": "progressive",
    "responseFormalism": "SAI",
    "steps": [
      {
        "id": "answer-opening-multiple-choice",
        "responses": [
          {
            "selection": "choiceLexingtonConcord",
            "action": "ButtonPressed",
            "input": "Lexington and Concord",
            "nodeRef": "node-choice-lexington-concord"
          }
        ]
      }
    ]
  }
}
```

`behavior.steps.responses` maps learner actions on nodes into rule facts. Native SPARC controls can also emit direct node-id actions such as `ButtonPressed`, `UpdateTextField`, `UpdateComboBox`, and `UpdateCheckbox`; use explicit behavior mappings when authored rules need custom SAI names or path-specific selections.

For authored-rule SPARC pages, executable rules live in top-level `productionRules`, not in descriptive `behavior.authoredProductionRules`. Current runtime validation fails clearly when `behavior.authoredProductionRules` is present because that field is not executable. SPARC AutoTutor is the explicit exception: its generic controller productions are runtime-owned, and an AutoTutor display that supplies top-level `productionRules` is rejected instead of overriding the selected controller policy.

A production rule matches facts about learner actions, document state, or instructional state, binds variables, checks optional tests, and applies effects. Rules can classify an answer, give feedback, update model practice, grow the document, or select a tutoring move. `reactiveRules` and node-level `visibleWhen`/`enabledWhen` authoring have been removed; they are not current authoring mechanisms.

`derivedFacts` declares supporting facts computed from working-memory conditions. Each entry needs a stable `id`, `when` conditions, optional `tests`, and a `fact` template with a `factType`. The runtime validates these through the same production-rule machinery. They let authors name an intermediate inference once and use it in subsequent rules, instead of repeating the same conditions in every action rule.

A production rule has:

| Field | Meaning |
|-------|---------|
| `id` | Stable rule id |
| `module` | Optional rule grouping; the competitive runtime identifies instructional alternatives by its designated module |
| `when` | Working-memory fact patterns |
| `tests` | Optional comparisons after variables bind |
| `then` | Effects to apply when the rule fires |

#### Conditions and tests

Production rules match working-memory facts. A rule has `when`, optional `tests`, and `then`.

Allowed production-rule condition forms:

| Condition | Purpose |
|-----------|---------|
| Fact pattern | Match a fact by `factType` and optional slot patterns |
| Negated fact pattern (`not`) | Match only when a fact pattern is absent |
| `any` | Require at least one child condition to match |
| `all` | Require every child condition to match |

Allowed slot pattern forms:

| Slot pattern | Purpose |
|--------------|---------|
| `literal` | Require an exact value |
| `bind` | Bind a slot value to a variable |
| `bound` | Require a slot to match an already-bound variable |
| `range` | Require a numeric value within optional inclusive/exclusive bounds; bounds may be expressions |

Common generated OLI learner events use `factType: "interface-event"` with slots such as `pageKey`, `selection`, `action`, and `input`.

Tests run after fact patterns bind variables.

Allowed operators:

`eq`, `neq`, `in`, `not-in`, `gt`, `gte`, `lt`, `lte`, `truthy`, `falsy`, `regex`, and `not-regex`. `truthy` and `falsy` need only the left expression; comparisons and regular-expression tests use the right expression. `in` and `not-in` require an array on the right and compare values without type coercion. `not-regex` is the complement of `regex`.

For semantic-node scoring, an authored `regex` is the response matcher rather than an additional exact-answer requirement. Without a regex, `acceptedValues` supplies alternatives, followed by `value`, `expected`, or the input's expected answer. Generated default feedback excludes all authored response matchers, including regular expressions and accepted-value lists.

Allowed expression forms:

| Expression | Purpose |
|------------|---------|
| `literal` | Fixed value |
| `variable` | Bound variable reference |
| `function` | Nested arithmetic function |

Allowed functions:

`add`, `subtract`, `multiply`, `divide`, `mod`, `gcd`, and `lcm`.

### Effects and document growth

Supported production-rule effect types include:

| Effect | Purpose |
|--------|---------|
| `invoke-action` | Call an explicitly registered runtime capability with an `actionId` and optional expression-valued `args`; exposed by runtime-owned rules, not the current visual palette |
| `classify` | Mark the learner action as `correct`, `incorrect`, `partial`, `study`, `skipped`, `unknown`, or `buggy` |
| `message` | Send `hint`, `buggy`, `success`, or `feedback` text to a target message node |
| `write-state` | Write addressed node state |
| `assert-fact` | Add a working-memory fact; `persist` and `identitySlots` control durable state and replacement identity |
| `terminate-production-phase` | Stop the current production execution after this rule fires |
| `history-event` | Record a rule-produced activity event with selection, action, input, optional outcome and values; at most one per rule |
| `credit` | Credit a KC |
| `model-practice` | Write adaptive model-practice history for a resolved model target |
| `append-node` | Add or replace a node at a frontier/box |
| `append-node-if-missing` | Add a node only if that id is not already present |
| `append-text` | Append text to an existing text node |
| `insert-node` | Insert a node before or after another top-level node |

For ordinary correctness feedback, pair these effects:

- `classify` records the outcome.
- `write-state` with key `correctness` targets the learner-facing node and drives correct/incorrect highlighting.
- `message` targets a `message-box` node and supplies the learner-facing feedback text.
- `credit` records KC credit.

For progressive feedback, use `append-node-if-missing` once and then `append-text`:

```json
[
  {
    "type": "append-node-if-missing",
    "frontier": "main",
    "boxId": "chapterFlowBox",
    "node": {
      "id": "node-remediation-feedback",
      "nodeType": "atomic",
      "atomType": "text-block",
      "placement": {
        "region": "chapterFlowBox"
      },
      "value": ""
    }
  },
  {
    "type": "append-text",
    "nodeId": "node-remediation-feedback",
    "separator": " ",
    "text": "Bunker Hill was an early major battle, but the war had already begun at Lexington and Concord."
  }
]
```

This creates one growing remediation paragraph instead of a new paragraph for every wrong answer.

Action arguments use the expression forms above. Actions run only after selection, and execution awaits their results before continuing. An unknown action is not an instruction to invent an implementation. The synchronous evaluator rejects action invocations; runtime capabilities require the action-aware execution path. Message effects can become replayed node-state writes; they are not inherently transient.

### Model references and progress display

`credit` records knowledge-component (KC) credit. `model-practice` connects learner response evidence to the shared adaptive model and writes ordinary practice history. A KC is the concept or skill identified by the author for model tracking.

A model-practice effect resolves an explicit `clusterIndex`, or a node attached to exactly one cluster through `clusterIndex`/`clusterIndices`, against display-level `clusterTargets`. Missing mappings, duplicate indices, and ambiguous node attachments fail clearly. A node-only `modelTarget` does not replace the cluster attachment for a production-rule effect.

```json
{
  "type": "model-practice",
  "outcome": "correct",
  "clusterIndex": 0,
  "nodeId": { "type": "variable", "name": "node" },
  "responseValue": { "type": "variable", "name": "input" },
  "input": { "type": "variable", "name": "input" }
}
```

The resolved display supplies the corresponding shared model identity. In standalone SPARC delivery, the unit engine constructs these mappings from the actual referenced lesson clusters. This fragment illustrates the resulting mapping:

```json
{
  "clusterTargets": [
    {
      "clusterIndex": 0,
      "label": "Determine least common denominator",
      "stimuliSetId": "sparc-fractions-addition",
      "stimulusKC": "fractions.lcd",
      "clusterKC": "fractions.addition",
      "KCId": "fractions.lcd",
      "KCDefault": "fractions.lcd",
      "KCCluster": "fractions.addition"
    }
  ]
}
```

Keep these identities consistent with the lesson's actual clusters and model targets. They allow SPARC practice and ordinary card practice to use the shared model without treating screen nodes as separate model stimuli.

Model-backed progress has two authoring surfaces:

| Surface | Behavior |
| --- | --- |
| `atomType: "learning-progress"` | Inline document progress chart; document placement is requested by the node itself |
| `display.progressReporter` | Optional object with `placement: "document"` or `"sidebar"`, plus optional `nodeId`, `label`, `showReferenceLines`, and `compact` |

An inline `learning-progress` node requests document placement even without `progressReporter`. A sidebar request keeps the shared progress panel enabled. `skill-bar` is a static visual and does not read model probabilities.

### AutoTutor instructional control

The current dynamic policies select the same registered adapter with different rule families:

```json
{
  "instructionalController": {
    "adapterId": "sparc-autotutor-v1",
    "policyId": "dynamic-instruction-agent-v2",
    "policyVersion": 1
  }
}
```

Use `dynamic-instruction-student-v2` for student selection, or `progressive-scaffolding-v1` for deterministic scaffolding. These are the three supported policies, all with `policyVersion: 1`. The lesson keeps its selected policy for authorized learners; account role does not substitute a different teaching strategy. [Lesson access](SPARC-Instructional-Cycle-Specification#lesson-access) is checked separately.

For a `unitType: "sparc-autotutor-dialogue"` document, the dialogue thread contains a nonblank `opening-tutor-message`. That authored problem remains context for evaluation and instruction generation. Expectation targets use `clusterKC`; their clean target text comes from `autoTutorTargets.expectations` when supplied or from the selected cluster cases. Misconceptions use `id` and text from `misconceptionTable.misconceptions` or the normalized `autoTutorTargets.misconceptions` view. `clusterTargets` connects numeric cluster references to shared model identities.

Do not duplicate those targets as `learningTarget.source`, `diagnostic.misconceptionSource`, or `dialogue.moveContent` facts. The runtime rejects the obsolete target-source structures. Top-level authored `productionRules` are also rejected on these AutoTutor pages: the selected controller owns the productions. New policy development changes the runtime rule family, not a private copied array in every package.

### Authoring and implementation guides

Use [Create and test a lesson](Quick-Start-Content-Creation) to package and upload content, including the [SPARC visual-editing workflow](Quick-Start-Content-Creation#editing-a-sparc-document). [TDF fields](Content-Creation-Reference-Tables) define lesson and unit settings; [Stimulus files](Stimulus-files-(content)) define page placement and media references. The [Developer Reference Guide](Developer-Reference-Guide#sparc-documents-and-productions) identifies the modules that implement document rendering, rule execution, and replay.

## Special conditions and retained mechanisms

TutorScript also supports deterministic rule ordering, progressive scaffolding, and timed worksheets. Their behavior depends on the selected document or policy.

### Salience and deterministic execution

Without a custom selector, the evaluator orders rules by descending `salience` (default zero), then by rule ID using `localeCompare`, and selects the first eligible activation. The optional numeric `salience` field therefore establishes priority for ordinary deterministic rules. Competitive selection uses its explicit selector and does not use salience as a probability weight.

### Deterministic scaffolding

`progressive-scaffolding-v1` uses Pump, Prompt, Hint, and Assertion moves under explicit target and progress conditions. Its Pump-to-Prompt transition belongs to that policy. The categorized policies instead offer the combinations described above.

The deterministic dialogue path commits a completed turn after successful evaluation and generation. Its graduation calculation can apply a maximum-turn limit. Categorized instruction uses the checkpointed persistence and completion rules in the [instructional-cycle reference](SPARC-Instructional-Cycle-Specification); authors should use the contract for their chosen policy.

### Timed worksheets

A specialized page can declare `worksheet` with positive `workDurationSeconds`, positive `reviewDurationSeconds`, and Boolean `randomizeQuestions`; all three are required. It contains 1–500 top-level semantic multiple-choice questions with valid model references. The semantic compiler supplies controls and scoring definitions.

```json
{
  "worksheet": {
    "workDurationSeconds": 600,
    "reviewDurationSeconds": 300,
    "randomizeQuestions": true
  }
}
```

The work phase accepts answers without displaying correctness. Submission or the work deadline waits for pending answer writes, then opens read-only review. Review uses the latest saved answer for each question and overlays correct answers. An unanswered question remains blank in review and writes an incorrect outcome with an empty response before review opens. Pending selections are saved first; an interrupted close records only the missing omissions on resume. Dashboard trials and accuracy count answer observations, including omissions, and exclude worksheet lifecycle events. Historical omissions without outcome records are not rewritten. Continue or the review deadline finishes the worksheet. Both durations are maximums; early continuation is available.

Question randomization happens once and preserves answer-choice order. Saved attempt state retains that realized order, phase, and deadlines. Answer changes write ordinary model-eligible practice history without applying a live adaptive-model update; reopening does not create a new completed attempt. Feedback exposure is recorded on actual appearances, including reopening, rather than on ordinary redraws. These are worksheet semantics, not the ordinary production-driven move-selection cycle.

For video delivery, follow [Worksheet checkpoints](videosession-(video-units-and-adaptive-logic)#worksheet-checkpoints); video unit configuration is maintained there. Worksheet controls follow interface language while authored content retains its authored language.

### Static displays and response timers

Production-rule SPARC documents own their interaction sequence and suppress the ordinary card response timeout. A static display does not acquire that behavior merely by containing nodes. Timed worksheets use their explicit work/review durations. General card timing belongs in [Content Creation Reference Tables](Content-Creation-Reference-Tables#runtime-timer-contract).
