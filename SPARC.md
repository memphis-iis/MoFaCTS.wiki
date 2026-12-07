# SPARC

SPARC is a research project for studying how instructional decisions affect learning. Its design distinguishes the knowledge a learner needs, the evidence that the learner has acquired it, and the instructional move to make next.

## Knowledge, evidence, and instruction

A **knowledge component** (KC) is a piece of knowledge or skill that a learner can acquire and use. An **expectation** states what the learner should demonstrate. A **misconception** is a specific incorrect idea that can produce a plausible answer. For example, a learner may claim that a 95% confidence interval contains 95% of individual observations. An answer that says nothing about individual observations leaves that misconception untested.

An **instructional move** is the teaching action aimed at a target. It can present a question, an explanation, or another form of support. The **response format** determines what the question lets the learner demonstrate. Selecting an explanation shows recognition. Supplying a relationship independently requires a different task. The tutor's estimate summarizes the evidence collected under those conditions. An independently scored outcome requires its own assessment.

## Knowledge component categories

SPARC classifies KCs by the learning processes they require. Fact, model, and rule can each stand alone or occur together. The identifiers below are used when a MoFaCTS lesson requires an authored category.

| Type | Authored category | Focus for constructing instruction and elicitation |
| --- | --- | --- |
| Fact | `fact` | Memory and fluency through retrieval and recall |
| Rule | `rule` | Induction and refinement through varying cases, generalization, discrimination, and application |
| Model | `model` | Understanding and sense-making through relational interpretation, self-explanation, prediction, reconstruction, or comparison of explanations |
| Fact–rule | `fact-rule` | Recall of an invariant factual relationship combined with functional application within its validity conditions |
| Fact–model | `fact-model` | Memory and recall combined with understanding and sense-making |
| Model–rule (principle) | `model-rule` | Induction and refinement combined with a model-based explanatory rationale |
| Fact–model–rule | `fact-model-rule` | All three focuses integrated around the same knowledge, including transfer to unfamiliar target-relevant cases |

The seven categories are SPARC's adaptation. Table 4 of the Knowledge–Learning–Instruction framework relates three kinds of KCs (facts, rules, and principles) to three learning processes (memory and fluency, induction and refinement, and understanding and sense-making). SPARC uses combinations of those processes to classify the instructional goal. [Koedinger, Corbett, and Perfetti, 2012, Table 4](https://pact.cs.cmu.edu/pubs/KLI-KoedingerCorbettPerfetti2012-pre.pdf#page=23)

For implementation details, see the [exact runtime prompt blocks for each of the seven categories](TutorScript-Syntax-Reference#kli-category-prompts).

Choose the category based on what learners must demonstrate. Use **fact–rule** when learners must recall a formula and decide when it applies. Use **model–rule** when learners must apply a rule and explain why it works. Classify a misconception by the corrective knowledge the learner needs.

For generation, combine the learning processes within one coherent move. A rule calls for varying cases so the learner can discriminate when it applies. A model calls for reasoning about relationships, such as predicting how changing one quantity affects another. A fact calls for retrieval of the association. A fact–model–rule target can bring all three together in an unfamiliar case. Match the novelty and the support to the learner’s needs.

## Instructional design and authoring

- [SPARC instructional cycle](SPARC-Instructional-Cycle-Specification) explains how categorized instruction selects a target and move and uses the learner’s response to guide the next turn.
- [Introduction to TutorScript](Introduction-to-TutorScript) shows how to configure the TDF, stimulus file, and KC rubric for a SPARC or AutoTutor lesson.
- [AutoTutor sessions](AutoTutor-Sessions) describes one dialogue application, including how lesson packages record the category of an expectation or misconception.

## Learner tools

The local Tools implementation provides a calculator and an English dictionary when the TDF unit sets `"sparcTools": true` (beside `sparcsession`). Omitted or false disables Tools without hiding Progress. This documentation describes the implementation; deployment must be verified separately. Open Tools beneath the upper-right Progress widget, or in that position alone on authored SPARC and worksheets.

The calculator uses MathLive and the full Cortex engine. It shows exact and approximate results, allows complex numbers, and starts in Degrees with a Radians option. The English dictionary uses Open English WordNet 2025, including inflected-form lookup, and displays the matched headword and separate senses. Dictionary definitions remain English regardless of interface language.

Each tool loads when first used. Closing Tools or switching tabs preserves the calculator and current values within the lesson visit. Leaving or reloading clears those values; public files can remain cached across browser/computer restarts, subject to browser eviction or clearing. Tools does not submit lesson answers, and lesson deadlines continue normally. All controls follow the active MoFaCTS theme.

Developer setup, asset preparation, licensing and verification are documented in [SPARC learner tools](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/sparc-tools.md).