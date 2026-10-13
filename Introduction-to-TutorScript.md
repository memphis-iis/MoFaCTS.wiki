# Introduction to TutorScript

**Last Updated:** 2026-10-09 | **For:** Educators, content authors, researchers, and developers | **Level:** Introductory through advanced

TutorScript describes what a lesson teaches, how learners interact with it, and how the tutor responds. Authors can combine practice, assessment, interactive documents, and AI dialogue in one lesson. Explicit production rules connect learner evidence to instructional decisions, while a language model can phrase the selected tutoring move.

TutorScript is written in JSON, giving human authors and AI tools a shared, inspectable lesson format. The [AutoTutor Prompt Production Rule](AutoTutor-Prompt-Production-Rule) shows how one rule coordinates learner evidence, instructional state, and AI generation.

Read the introduction for the lesson model, or use the index for examples and the authoring reference. Examples of individual nodes, pages, and rules are fragments; connect them to the lesson's content and response mappings before upload.

## On this page

- [Lesson structure and content](#lesson-structure-and-content)
- [Package anatomy and lesson units](#package-anatomy-and-lesson-units)
- [SPARC documents and page identity](#sparc-documents-and-page-identity)
- [Layout and glue](#layout-and-glue)
- [Learner actions and production rules](#learner-actions-and-production-rules)
- [Adaptive-model integration](#adaptive-model-integration)
- [Visual rule authoring](#visual-rule-authoring)
- [Durable SPARC progress and resume](#durable-sparc-progress-and-resume)
- [AutoTutor instructional control](#autotutor-instructional-control)
- [Timed worksheets](#timed-worksheets)
- [Authoring workflow and checklist](#authoring-workflow-and-checklist)
- [Implementation ownership](#implementation-ownership)

## Lesson structure and content

TutorScript separates lesson structure from lesson content. A complete package usually contains:

1. a TDF file that names the lesson, selects the stimulus file, and defines units
2. a stimulus file containing the authored instructional content, prompts, responses, and SPARC documents
3. optional media files referenced by the stimulus content

The TDF file answers questions like:

- What is the lesson called?
- Which stimulus file does it use?
- Which units run, and in what order?
- Is this a learning session, assessment session, video session, AutoTutor session, or SPARC session?

The stimulus file answers questions like:

- What content appears on the screen?
- What answer or learner action is expected?
- What media, nodes, feedback, or rules belong to a stimulus?

A minimal TDF points at a stimulus file:

```json
{
  "tutor": {
    "setspec": {
      "lessonname": "My Lesson",
      "stimulusfile": "my_stims.json",
      "userselect": "true"
    },
    "unit": [
      {
        "unitname": "Practice",
        "learningsession": {
          "clusterlist": "0",
          "unitMode": "distance"
        }
      }
    ]
  }
}
```

A minimal stimulus file organizes items into clusters:

```json
{
  "setspec": {
    "lessonname": "My Lesson",
    "clusters": [
      {
        "clusterKC": "geography.capital.france",
        "stims": [
          {
            "display": {
              "text": "What is the capital of France?"
            },
            "response": {
              "correctResponse": "Paris"
            }
          }
        ]
      }
    ]
  }
}
```

## Package anatomy and lesson units

The key TDF fields are:

| Field | Meaning |
|-------|---------|
| `tutor.setspec.lessonname` | Display name of the lesson |
| `tutor.setspec.stimulusfile` | Stimulus JSON filename in the package |
| `tutor.setspec.userselect` | Whether students can select the lesson |
| `tutor.unit` | Ordered list of units in the lesson |
| `unitname` | Name of one unit |
| `learningsession` | Adaptive card-style practice unit |
| `assessmentsession` | Fixed assessment unit |
| `videosession` | Video unit |
| `autotutorsession` | AutoTutor unit |
| `sparcsession` | SPARC instructional document unit |

A SPARC unit uses `sparcsession`:

```json
{
  "unitname": "Progressive History Practice",
  "sparcsession": {
    "pageId": "sparc-american-history-progressive",
    "unitMode": "distance"
  }
}
```

The matching stimulus file declares the selected page once in `setspec.sparcPages`:

```json
{
  "setspec": {
    "sparcPages": [{
      "pageId": "sparc-american-history-progressive",
      "display": {
        "schema": "tutorscript-sparc/2.0",
        "unitType": "sparc-progressive-chapter",
        "nodes": [],
        "behavior": {},
        "productionRules": []
      }
    }]
  }
}
```

The TDF selects the SPARC page for document delivery. `sparcsession.pageId` names an entry in `setspec.sparcPages`; it is required when the stimulus file contains multiple pages. Current standalone SPARC delivery derives its model clusters from the selected page's node and rule references. The empty `nodes`, `behavior`, and `productionRules` above show the enclosing structure only; they do not define a runnable exercise or its model references.

SPARC model references come from the page's `clusterIndex`/`clusterIndices` attachments and model-practice effects. A separate SPARC `clusterlist` is not the current source of those references. Shared model history informs practice estimates; only SPARC document events reconstruct the SPARC interface state.

## SPARC documents and page identity

SPARC TutorScript is a declarative document tree. Authors describe nodes, groups, layout intent, learner actions, and rules. The runtime renders and executes that document.

The enclosing `sparcPages[].pageId` is the single authored page identity. Runtime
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
| `workingMemoryFacts` | Initial facts available to rules |
| `productionRules` | Executable rule objects for authored-rule SPARC pages; omit for SPARC AutoTutor pages, whose selected controller policy supplies runtime-owned rules |
| `clusterTargets` | Cluster-index mappings to shared model-practice identities |
| `derivedFacts` | Fact-producing rules evaluated from working-memory conditions |
| `instructionalController` | Explicit adapter and policy selection for runtime-owned instructional control |
| `worksheet` | Fixed-question work and review durations and question-order randomization |
| `progressReporter` | Optional request for document or sidebar model-progress display |
| `response` | Scoring/evaluation metadata |

Nodes have stable ids:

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
| `message-box` | Rule-addressed feedback, hint, success, or buggy-message target |
| `button` | Learner action button |
| `text-input` | Single-line learner text or numeric input |
| `dropdown` | Renderer-backed select-one input |
| `select` | Legacy select input recognized by the SPARC trial-display bridge |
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

Converted OLI content currently produces concrete SPARC groups for sections, examples/OLI groups, multiple choice, select-many TargetedCATA, dropdown exercises, text-input exercises, short-answer exercises, answer lists, checkbox rows, dropdown rows, text-input rows, and panel selectors for alternative tool directions such as Excel, R, and calculator panels.

### Adaptive progress display

SPARC can also report live adaptive-model progress when the document is connected to model-practice identities. The authored display may place an inline progress node:

```json
{
  "id": "node-learning-progress",
  "nodeType": "atomic",
  "atomType": "learning-progress",
  "label": "Progress"
}
```

or request the shared sidebar progress panel:

```json
{
  "progressReporter": {
    "placement": "sidebar",
    "label": "Progress"
  }
}
```

`progressReporter.placement` must be `"document"` or `"sidebar"`. An inline `learning-progress` node requests document placement even when `progressReporter` is omitted. A sidebar request keeps the shared progress panel enabled; otherwise SPARC disables the sidebar panel and relies on document placement when requested.

## Layout and glue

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

## Learner actions and production rules

Production-rule SPARC documents own their interaction sequence and suppress the ordinary card response timeout. A static SPARC display does not acquire this behavior solely by containing nodes. Timed worksheets use their explicit work/review durations described below. Keep timer policy distinct from the page's layout and from ordinary `drill` timing.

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

`behavior.steps.responses` maps learner actions on nodes into rule facts. This is the path for preserving CTAT-style SAI labels, authored paths, and focused-selection hint behavior. Native SPARC controls can also emit direct node-id actions such as `ButtonPressed`, `UpdateTextField`, `UpdateComboBox`, and `UpdateCheckbox`; use explicit behavior mappings when authored rules need legacy SAI names or path-specific selections.

For authored-rule SPARC pages, executable rules live in top-level `productionRules`, not in descriptive `behavior.authoredProductionRules`. Current runtime validation fails clearly when `behavior.authoredProductionRules` is present because that field is not executable. SPARC AutoTutor is the explicit exception: its generic controller productions are runtime-owned, and an AutoTutor display that supplies top-level `productionRules` is rejected instead of overriding the selected controller policy.

A production rule matches facts about learner actions, document state, or instructional state, binds variables, checks optional tests, and applies effects. Rules can classify an answer, give feedback, update model practice, grow the document, or select a tutoring move. `reactiveRules` and node-level `visibleWhen`/`enabledWhen` authoring have been removed; they are not current authoring mechanisms.

`derivedFacts` declares supporting facts computed from working-memory conditions. Each entry needs a stable `id`, `when` conditions, optional `tests`, and a `fact` template with a `factType`. The runtime validates these through the same production-rule machinery. They let authors name an intermediate inference once and use it in subsequent rules, instead of repeating the same conditions in every action rule.

A production rule has:

| Field | Meaning |
|-------|---------|
| `id` | Stable rule id |
| `module` | Optional grouping name |
| `salience` | Higher-priority rules fire first |
| `when` | Working-memory fact patterns |
| `tests` | Optional comparisons after variables bind |
| `then` | Effects to apply when the rule fires |

### Conditions and tests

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

### Correct-answer rule

Example correct multiple-choice rule:

```json
{
  "id": "history.mc.correct.lexington-concord",
  "module": "american-history-progressive",
  "salience": 20,
  "when": [
    {
      "factType": "interface-event",
      "slots": {
        "pageKey": {
          "type": "bind",
          "variable": "pageKey"
        },
        "selection": {
          "type": "literal",
          "value": "choiceLexingtonConcord"
        },
        "action": {
          "type": "literal",
          "value": "ButtonPressed"
        },
        "input": {
          "type": "literal",
          "value": "Lexington and Concord"
        }
      }
    }
  ],
  "then": [
    {
      "type": "classify",
      "outcome": "correct"
    },
    {
      "type": "write-state",
      "write": {
        "target": {
          "pageKey": {
            "type": "variable",
            "name": "pageKey"
          },
          "nodeId": {
            "type": "literal",
            "value": "node-choice-lexington-concord"
          }
        },
        "key": "correctness",
        "value": {
          "type": "literal",
          "value": "correct"
        }
      }
    },
    {
      "type": "message",
      "messageType": "success",
      "template": "Correct.",
      "target": {
        "pageKey": {
          "type": "variable",
          "name": "pageKey"
        },
        "nodeId": {
          "type": "literal",
          "value": "node-mc-feedback-message"
        }
      }
    },
    {
      "type": "credit",
      "kc": "american-revolution-opening"
    }
  ]
}
```

### Effects and document growth

Supported production-rule effect types include:

| Effect | Purpose |
|--------|---------|
| `classify` | Mark the learner action as `correct`, `incorrect`, `partial`, `study`, `skipped`, `unknown`, or `buggy` |
| `message` | Send `hint`, `buggy`, `success`, or `feedback` text to a target message node |
| `write-state` | Write addressed node state |
| `assert-fact` | Add a working-memory fact; `persist` and `identitySlots` control durable state and replacement identity |
| `terminate-production-phase` | Stop the current salience-ranked production run after this rule fires |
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

## Adaptive-model integration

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

## Visual rule authoring

The SPARC visual editor exposes node-centered rule authoring. Select a rendered node, then use **Node Rules** above the insert palette to create or edit rules attached to that node. The panel generates executable top-level `productionRules`; it does not write descriptive `behavior.authoredProductionRules`.

The canvas also supports editing authored text and control values directly. **Show node hierarchy** exposes the outline when you need to select a nested node. Text formatting tools appear for the selected rich-text node. Editing a document changes its authored content; learner responses and progress are recorded separately during delivery.

Rich-text controls cover emphasis, underline and strikethrough, subscript and superscript, headings, lists, quotations, code blocks, alignment, theme colors, highlighting, links, images, embeds, and tables. Table controls add or remove rows and columns. Undo, redo, and the HTML source view support more detailed editing. Group containers organize child nodes; add a text or HTML node when you want a visible section heading.

Use the image controls to supply a source URL and alt text. Embedded frames require an HTTPS URL; a localhost URL refers to the learner's own machine and will not make an author-only service available to other learners. Rich HTML uses a restricted vocabulary: inline event handlers and arbitrary inline styles are not supported, and formatting uses the supported theme classes and attributes. Task-list checkboxes inside rich text are disabled display content; use SPARC interactive nodes for learner input.

Current author-facing templates include:

| Template | Typical use |
|----------|-------------|
| Correct answer | Classify the selected node response as correct, write node state, show feedback, and optionally credit a KC |
| Specific wrong answer | Give targeted feedback for one known wrong answer |
| Default wrong answer | Catch answers that do not match the configured expression |
| Buggy misconception | Mark a known misconception path as `buggy` |
| Hint request | Emit a hint message and write hint state |
| Procedural step | Check a step answer, assert a model fact, write node state, and credit a procedural KC |
| Reveal or update node | Write state on this node or another node |
| Credit/model update | Record model practice or KC credit for a node action |

Formula matches use the same `SparcRuleExpression` AST as hand-authored rules. The editor stores formulas as `literal`, `variable`, or `function` expressions, not as raw text. Supported functions are the production-rule functions listed above.

When a formula references variables, the Node Rules panel must bind those variables through fact patterns. For example, a fraction LCD rule that checks `lcm(d1, d2)` must bind `d1` and `d2` from a `problem` fact before the test runs. The editor validates generated rules and blocks drafts with unbound variables.

The fraction presets are convenience templates over the same rule language. They cover common fraction-addition steps such as:

- least common denominator: `lcm(d1, d2)`
- common-denominator product: `multiply(d1, d2)`
- added-denominators misconception: `add(d1, d2)`
- converted numerator: `multiply(n, divide(D, d))`
- added converted numerators
- reduced denominator using `gcd`

Existing node-attached rules can be loaded back into the Node Rules panel for template-level edits when they match the common generated shape. The raw Production Rules tab remains the advanced editor for arbitrary fact patterns, tests, and effects.

## Durable SPARC progress and resume

SPARC progress is retained in learner history. When a learner returns to a document, the runtime reconstructs its state from the authored initial state and the saved SPARC events. This includes retained node values and progressive document operations, so reopening a document does not depend only on the browser's current memory.

Resume identity includes the authenticated learner, lesson, unit, and document page. Keep page and node IDs stable when updating content that learners have already started. Course assignments add their own history scope. The server authorizes history access; a browser session identifier does not replace the learner's account identity. Resume behavior for timed worksheets is described in the worksheet section below.

## AutoTutor instructional control

The new admin dynamic-instruction policies, `dynamic-instruction-agent-v1` and
`dynamic-instruction-student-v1`, offer question; explanation then question; and
explanation with worked example or figure then an isomorphic question. They give
feedback before selection, retain the canned opening and existing evaluator, and
use the admin cycle's eligibility/completion behavior. The student also has
next-KC navigation. See [SPARC Instructional Cycle Specification](SPARC-Instructional-Cycle-Specification#dynamic-instruction-october-12-2026)
for their configuration and implementation status. The scaffold moves and
general AutoTutor turn-limit behavior described below belong to the earlier policies.

SPARC AutoTutor uses production rules to connect learner evidence to the next instructional move. Response evaluation updates what the learner has expressed about authored expectations and misconceptions. Rules combine that evidence with retained document state to select a Pump, Prompt, Hint, Assertion, question response, or summary. A language model phrases the selected move, and the completed turn is saved for replay.

Immediate feedback accompanies the selected move and is grounded in the latest response evidence. An active misconception is an incorrect belief to repair, not correct content to endorse. Correct expectation content supplies the repair context when the selected move needs it. These are constraints on tutor generation; authors still need to review delivered dialogue before using it with learners.

In the dialogue surface, Enter in `learner-response-input` submits a nonblank response through the same submission flow as the dialogue's submit control. This behavior is scoped to dialogue delivery; it is not a general rule that Enter submits every authored SPARC control.

Submission shows a pending state while scoring, tutor generation, and persistence run. A failed submission displays an inline error and restores the response for review or retry. A progress preview during submission is not proof that the completed turn was saved.

The dialogue progress display summarizes expectation coverage and remaining misconception evidence. An expectation at or above the coverage threshold receives full progress credit; lower coverage contributes partial credit. The misconception score sums support for misconceptions at or above the active threshold. It is an evidence score, not a count of wrong answers or a course grade. The transcript grows as turns are recorded, and submitted dialogue inputs are cleared for the next response.

Scoring preserves retained evidence for authored targets that a valid update omits; omission does not erase previous coverage or misconception support. Unknown or duplicate target IDs and scores outside the required range are rejected. When the dialogue completes, the surface offers **Continue** in place of response submission, leaving the learner in control of advancement.

The scorer identifies whether a contribution supports, contradicts, or leaves each target unaddressed, together with evidence strength. The runtime converts this evidence into retained scores: expectation coverage can increase, while explicit contradiction can clear misconception support. `supportStrength` names evidence for an incorrect belief, rather than the AI's confidence in its own judgment. This separation keeps the dialogue controller's state update explicit and reviewable.

Evidence is assessed across the learner's contributions through the current turn. Complementary explanations and later self-corrections can establish knowledge together; repeating the same meaning does not accumulate extra credit. Tutor hints and assertions provide context, and count as learner evidence only when the learner later adopts, explains, applies, or correctly confirms the idea. The latest contribution's answer/question/off-task classification remains separate from that cumulative assessment.

SPARC AutoTutor dialogue pages use the SPARC document runtime for the learner-facing dialogue UI, while target content is supplied through a clean display-level AutoTutor target view.

SPARC 2.0 AutoTutor pages explicitly select `instructionalController.adapterId: "sparc-autotutor-v1"` and `policyId: "progressive-scaffolding-v1"` version 1. AutoTutor move-selection productions are runtime-owned: authors must not copy a `productionRules` array into these displays. The adapter projects scored expectations and misconceptions as `instructional.candidate` facts without preselecting a target. Runtime productions compare those candidates with the canonical `instructional.activeCycle`, `instructional.progress`, and `instructional.cycleStatus` facts and assert exactly one `instructional.decision` for each assessment snapshot.

Any misconception at or above `dialogue.thresholds.misconceptionThreshold` has categorical priority over expectations. If more than one qualifies, the maximum misconception is selected. A new misconception, including one that interrupts an expectation cycle, starts with a targeted Prompt. If no misconception qualifies, the maximum eligible expectation starts with a Pump. A productive Pump remains a Pump; only a Pump without meaningful gain advances to Prompt. The default minimum progress is 0.2; an authored controller parameter can set a value from 0 to 1. These policies are expressed by production conditions rather than by a separate target selector.

A Pump is an open invitation to continue and must not identify or narrow missing target content; its utterance request therefore withholds authored target content, semantic target identifiers, pedagogical target state, and planner state from the language model. A Prompt requests a specific missing element, a Hint supplies a clue toward it, and an Assertion states it directly before checking learner uptake.

Learner-question productions take priority over ordinary scaffolding. A legitimate lesson question fires the nonterminal `dialogue.question.defer`, contributes a brief deferral modifier, and then continues forward chaining into the normally eligible instructional production; an off-topic or inappropriate question fires its own scope-refusal production, whose `then` directly generates the reply.

The v2 runtime does not load or convert v1 SPARC content or histories. All authored SPARC configuration must be converted before deployment.

For `unitType: "sparc-autotutor-dialogue"`:

- the dialogue thread must contain `opening-tutor-message` with a nonblank `value`; this is the authored problem statement passed unchanged to both learner-response scoring and tutor-utterance generation
- `dialogue.graduation.maxTurns` is the total learner-submission budget; authored values are authoritative, and omission uses a runtime default of 50
- `dialogue.graduation.maxActiveMisconceptions` is enforced together with required expectation coverage; reaching `maxTurns` still ends with a partial-progress summary and a learner-controlled Continue action
- expectation targets are addressed by `clusterKC`
- expectation text is supplied by the clean `autoTutorTargets.expectations` entries when present, or derived from the selected cluster cases; each entry must provide its `clusterKC` and nonblank text
- misconception targets are addressed by `id`
- misconception text comes from `misconceptionTable.misconceptions` or the normalized `autoTutorTargets.misconceptions` view
- `clusterTargets` maps numeric `clusterIndex` values to `clusterKC` for SPARC model-practice identity

Do not author duplicated AutoTutor target facts such as `learningTarget.source`, `diagnostic.misconceptionSource`, or `dialogue.moveContent`. SPARC AutoTutor runtime rejects those old target-source structures and builds tutor utterance context from the selected runtime move plus the clean expectation or misconception text.

### A complete prompt rule

The [AutoTutor Prompt Production Rule](AutoTutor-Prompt-Production-Rule) shows the complete runtime-owned rule that advances an expectation cycle from Pump to Prompt after insufficient progress. Its conditions bind the current assessment, active target, cycle, and progress, require that no eligible misconception takes priority, and prevent a second decision for that assessment. Its effects record the decision, select the prompt, advance the cycle, and invoke `autotutor.generate-move` to generate the selected move. The rule also binds the response event to its assessment, so the decision uses evidence for that submission. The separate page contains the full JSON rule without commentary.

### Production execution and saved turns

Each student response enters the SPARC production engine directly. The runtime
AutoTutor overlay includes an evaluation production that invokes AI evaluation
and updates student-state facts. Instructional productions require the assessment
for that response; the applicable production then invokes its move-specific
generator and presents the result. The sequence emerges from these rule
dependencies. There is no surrounding procedure that scores before running the
rules or generates after they finish, and no separate production that merely
executes an already selected move.

The runtime `invoke-action` effect calls a registered capability only when its
production fires. Execution awaits the result, applies its facts and writes, and
continues matching without repeating completed activations. AutoTutor saves one
completed turn after successful execution. A failed evaluation or generation
saves no partial turn, so retrying may repeat evaluation. Existing completed-turn
history remains readable.

These changes require no edits to existing SPARC AutoTutor TDF or stimulus files:
the runtime constructs the overlay from the existing adapter and policy selection
at initialization and resume. The `progressive-scaffolding-v1` policy and its
authored targets, thresholds, and parameters retain their meanings. Runtime
capability actions are not additional fields authors must place in lesson files.

## Timed worksheets

A page can opt into shared fixed-question worksheet delivery with `display.worksheet` containing positive `workDurationSeconds`, positive `reviewDurationSeconds` and Boolean `randomizeQuestions`. All three are required. The page contains 1–500 top-level semantic multiple-choice questions with normal stimulus/model references. The semantic compiler remains the source of response intents and correct answers.

Worksheet controls and status messages follow the learner’s interface language. Authored prompts, choices, answers and feedback retain their authored text; interface-language selection does not translate lesson content.

Each answer or answer change writes one ordinary model-eligible SPARC answer record. The worksheet deliberately does not apply the live adaptive model-update request. Correctness is not displayed during work. No answer means no answer record. Submit and Continue or the work deadline waits for pending writes and opens feedback without batch grading or another answer write.

Feedback uses the latest recorded selection per question in the same worksheet scope, preserves realized randomized order, and overlays correct answers on a read-only replica. A blank response remains blank with an incorrect visual indication and no fabricated model evidence. Continue and the review deadline finish review. Both durations are maximums, and early continuation is available in both phases.

The existing history collection retains attempt identity, phase, deadlines and question order in non-answer SPARC lifecycle records. Answer records carry the same `sparc.worksheet` scope; there is no second answer store. Feedback exposure is logged after each actual rendered appearance, including reload. Redraws and transport retries do not add exposures. Existing instruction history still records Continue. Reopening a completed learner/lesson/unit/page/checkpoint/course-assignment scope retains completion; it does not create a new attempt. Conflicting history fails explicitly.

Use `sparcsession.pageId` for standalone delivery or video worksheet checkpoint delivery. The shared controller lives in `learning-components/units/sparcsession/sparcWorksheet.ts`; app rendering and persistence remain in `mofacts/`. Schema/compilation and pure tests do not establish saved-history integration or browser delivery.

For example, a page can define:

```json
{
  "worksheet": {
    "workDurationSeconds": 600,
    "reviewDurationSeconds": 300,
    "randomizeQuestions": true
  }
}
```

Randomization shuffles questions once and preserves their choices. For video checkpoints, set `videosession.checkpointBehavior` to `"worksheet"`, supply strictly increasing nonnegative `questiontimes`, and provide one `videosession.worksheet.pageIds` entry per timestamp. Each page owns its own durations and randomization; the video does not define a second copy.

## Authoring workflow and checklist

Use this workflow for TutorScript packages:

1. Start from a working package in the configuration repository.
2. Give every meaningful object a stable `id`.
3. Keep TDF structure in the TDF file and screen/content behavior in the stimulus file.
4. For SPARC, author declarative nodes and semantic objects; let runtime expansion create concrete subnodes where supported.
5. Put executable rules for authored-rule SPARC pages in top-level `productionRules`; omit that field for SPARC AutoTutor pages because their controller rules are runtime-owned.
6. Use `behavior.steps.responses` to map learner node actions into SAI facts.
7. Use `message` effects for transient correctness, hints, buggy messages, and feedback.
8. Use progressive operations for document growth at the frontier.
9. For model-backed SPARC practice, define `clusterTargets`, use `model-practice` effects, and add `learning-progress` or `progressReporter` only when model targets are valid.
10. Validate JSON before upload.
11. Upload the package and smoke-test one or two representative learner actions.

Common mistakes:

- `tutor.setspec.stimulusfile` does not match the actual stimulus filename
- `sparcsession.clusterlist` points at a cluster that is missing
- a rule message targets the wrong `nodeId`
- a learner input node has no matching `behavior.steps.responses` entry
- a `model-practice` effect names a cluster index absent from `clusterTargets`
- a SPARC progress reporter is added without valid model-practice configuration
- remediations create many new nodes when one growing feedback paragraph is intended
- authored descriptive rule notes are left in `behavior.authoredProductionRules`, which is not executable
- layout is treated like fixed CTAT regions instead of SPARC boxes, glue, nodes, and frontiers

Keep these boundaries clear:

- Authored TutorScript is the clean content representation.
- Runtime expansion and compiled executable rules are implementation details.
- SPARC is a declarative, node-based instructional document system.
- CTAT examples can inform visual and pedagogical expectations, but BRD/example tracing is not the SPARC runtime architecture.

## Implementation ownership

The machine-readable authoring catalog is maintained in `learning-components/units/sparcsession/sparcAuthoringCatalog.ts`. Editor integrations should use it directly rather than copying tables from this page.

For implementation work, document replay belongs to `learning-components/units/sparcsession/sparcDocumentReplay.ts` and `sparcStateReplay.ts`. The app's `sparcRuntimeState.ts` and `unitEngineService.ts` load and hydrate durable history through `getSparcHistoryForUnit`.

SPARC TutorScript has these related layers:

| Layer | Purpose | Source |
|-------|---------|--------|
| Trial display | Learner-facing SPARC display payload, including `nodes`, `behavior`, `workingMemoryFacts`, `productionRules`, and `response` | `learning-components/trial-displays/sparc/SparcTrialDisplayAdapter.ts` |
| Authored document | Runtime document graph with stable node addresses, state, rules, replay, and validation | `learning-components/units/sparcsession/sparcSessionContracts.ts` |
| Editor catalog | Palette entries and schemas for authorable nodes, groups, layouts, and rule objects | `learning-components/units/sparcsession/sparcAuthoringCatalog.ts` |
| Visual editor | Editor orchestration, node palette, selected-node controls, rich text, and rule editing | `mofacts/client/views/experimentSetup/sparc/SparcAuthoringEditor.svelte` and its neighboring editor components and helpers |
| AutoTutor actions | Response evaluation and move generation invoked by runtime-owned productions | `learning-components/units/sparcsession/sparcAutoTutorRuleRuntime.ts` and `sparcProgressiveScaffoldingRules.ts` |
| Rule execution and replay | Fact matching, rule ordering, effect execution, and reconstruction from retained history | `learning-components/units/sparcsession/sparcProductionRuleEvaluator.ts`, `sparcDocumentReplay.ts`, and `sparcStateReplay.ts` |
| Model progress | Shared model-practice updates, model target identities, and progress snapshots used by SPARC and learning sessions | `learning-components/runtime/modelPracticeRuntime.ts`, `learning-components/models/adaptive-logistic/modelProgressProvider.ts`, and the document progress UI in `SparcSessionSurface.svelte` |

Do not treat converted OLI output as a separate runtime. It is SPARC TutorScript generated by the converter.

The source catalog contains atomic, group, and semantic nodes; layout policies and glue modes; rule conditions, tests, expressions, and effects. Model-practice identities and progress placement are part of the display/runtime contract. Removed reactive-condition authoring must not be reintroduced by copying an older catalog.

Converted OLI material can contain visible diagnostic blocks for unsupported source activities. Review these diagnostics before assigning the lesson; a diagnostic is evidence of missing instructional content, not evidence that conversion or delivery succeeded.
