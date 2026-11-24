# AutoTutor Sessions

**Last Updated:** 2026-11-10 | **For:** Teachers, content authors, experimenters, and researchers | **Level:** Advanced

Audience: Advanced authors and researchers. AutoTutor sessions require structured content authoring, an OpenRouter model configuration, and study/privacy review before learner use.

## Categorized dialogue targets

Use the [SPARC knowledge component categories](SPARC#knowledge-component-categories) when authoring a categorized dialogue package. Set `category` on each entry in `autoTutorTargets.expectations` and `autoTutorTargets.misconceptions`. Use `fact`, `model`, `rule`, `fact-model`, `fact-rule`, `model-rule`, or `fact-model-rule`. Upload validation reports a missing or invalid category against the affected target. For an expectation, classify what the learner should know. For a misconception, classify the knowledge that corrects it. The tutor uses the authored category throughout instruction.

## Student-selected SPARC move menu

The student-selected condition presents three compact columns: KC, move, and question
type. **Same KC** is selected initially; **Next KC** is the alternative. Neither the
move nor question type has a default. Choose Next KC first if you want to change
targets: selecting both a move and question type immediately begins that move on
the selected KC, without another confirmation or menu.

The move labels are **Question (Q)**, **Explain + Q**, **Explain + support + Q**, and
**Explain + visual + Q**. Question types are **Text answer**, **Fill in the blank**,
**Multiple choice**, and **True / false**. Each column permits one choice. Other
choices in that column look subdued but remain clickable until generation starts.
The menu uses the active application theme and shrinks proportionally when needed
to fit a phone screen without wrapping its labels. Accepted choices and generated
components retain their existing retry and resume behavior.

Past choices appear as a compact, read-only row showing only the selected KC,
move, and question type, using the same labels as the active menu. Existing
history is reconstructed without rewriting learner records. The row has no
outer selection outline, and the first history row is kept clear of the floating
Progress control when the two would overlap on a narrow screen.

Multiple-choice and true/false answer buttons use compact padding. A clicked
answer stays marked in the original question and is not repeated as a learner
chat message, including after reload. Typed and fill-in answers still appear as
learner messages. Saved answer evidence and scoring are unchanged.

## Supported AutoTutor instruction

Current AutoTutor dialogue runs through `sparcsession`, the `sparc` engine, and the `sparc-autotutor-v1` instructional adapter. Use [Introduction to TutorScript](Introduction-to-TutorScript#autotutor-instructional-control) and [SPARC Instructional Cycle Specification](SPARC-Instructional-Cycle-Specification) for supported authoring and runtime behavior.

For categorized SPARC lessons, `unit.sparcsession.orientationMode` controls KC/progress headings and transition bridges: `full` (default), `headings`, or `off`. Saved turns retain their accepted mode when this setting changes. See the [TDF field reference and configuration example](Content-Creation-Reference-Tables#sparc-turn-orientation).

The original standalone `autotutorsession` engine, deterministic planner/state machine, and dedicated chat surface have been removed. Upload and launch reject that selector; it is never translated automatically into SPARC.

Learner histories, model state, assignments, and saved SPARC decisions are retained. Historical analytics and exports can still interpret old AutoTutor records. There is no data migration or implicit content conversion.
