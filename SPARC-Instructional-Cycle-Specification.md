# SPARC Instructional Cycle

A categorized SPARC lesson starts with an expectation, presents instruction, assesses the learner's answer, and chooses what to teach next. The agent and student policies share target categories, response formats, and assessment rules. The agent selects an eligible move. The student chooses from the menu. [Knowledge component categories](SPARC#knowledge-component-categories)

[Target progression](#target-progression) · [Moves and assistance](#instructional-moves-and-assistance) · [Question design](#questions-and-instructional-support) · [Assessment](#assessment-and-feedback) · [Reusable instruction](#finding-reusable-instruction) · [Media](#images-and-video-passages) · [Access](#lesson-access)

## Student-assisted mastery preview

Student-selected units may enable `sparcsession.learningPreview: true`. Choices remain provisional until Confirm; false or omitted preserves immediate selection. The compact bar labels assessed ability plus the selected move's assistance (in logits, converted to probability) as Mastery. Best Case and Worst Case add the format's respective fixed correct/incorrect logit increment to this assisted baseline. The baseline, probability gain/loss and projected percentage are on the bar, with a crown at the unchanged 80% criterion. Gains extend the fill with hatching; losses overlay alert-colored hatching backward. Gain/Loss displays the absolute probability difference as a percentage (percentage points, not relative percent change); logit increments stay internal. The sign determines Gain versus Loss, independently of the selected case. Only one case is displayed at a time, and changing cases never submits a response.

The actual award remains format/outcome dependent: text 2.8/1.4, cloze 2.1/1.05, multiple choice 1.4/0.7 and true/false 0.7/0.35 (correct/incorrect logits). The eight parameters are independent. AI evaluation supplies correctness. Accumulated knowledge starts at logit(0.2) and still owns progress/completion; assistance does not alter the stored award. Appearance uses the central theme, with localized labels and accessible case/criterion descriptions.

## Target progression

During upload, the server builds a relationship graph for the authored expectations. When they cover two or more distinct `clusterKC` identities, it embeds their text with `google/gemini-embedding-001` to compute the relationships. See [controller and policy](AutoTutor-Sessions#controller-and-policy) for lesson context and [OpenRouter configuration](AutoTutor-Sessions#openrouter-configuration) for credentials. The first instruction or choice menu appears before any assessed learner turn.

With an [authored starting knowledge component](AutoTutor-Sessions#starting-knowledge-component), upload computes a maximum-weight Hamiltonian path through the complete graph, with that KC fixed first. There is no relationship cutoff. The HiGHS solver uses integer weights at six-decimal precision and adds subtour cuts until it proves an optimal path. It runs in a disposable server worker. A failed or unproved solve stops upload.

The server saves `kcGraph.chain` facts keyed by starting KC. Different unit starts on the same page receive separate paths. Packages cannot supply `kcGraph.*` facts or relationship weights, and exports omit generated graph facts. The TDF setting is the authored start. An absent, incomplete, or mismatched generated chain is an error.

During practice, the next target is the first KC on that path below the coverage criterion, normally 0.8. Incidental credit can therefore skip a KC already covered. An unfinished active cycle continues, and misconception repair has priority. Both conditions use the same target sequence. The agent advances automatically; the student initiates advancement with Next KC. Offering a student menu does not change the active target. Same KC retains the last chosen goal; Next KC selects the unfinished goal the agent would choose, skipping completed goals. If the student requests advancement before completing the current expectation, selection uses the shared ranking with that expectation excluded. Next KC is unavailable when no other eligible goal exists. Resume reconstructs coverage from saved history and scans the same path while retaining accepted decisions.

Without a configured start, the first target is the most central expectation, with stable target ID breaking ties. Subsequent automatic ranking combines frontier (0.5), coherence (0.3), and centrality (0.2), then subtracts remaining instructional need from that structural score. The preceding expectation is the relationship anchor, including when it has just met criterion. During a misconception interruption, the anchor remains the most recent KC from saved instruction. Active cycles and misconception priority still apply. Student-initiated advancement uses the same ranking; it does not use a separate authored-list cycle. Accepted choices and already presented instruction remain stable on resume.

The [instructional-cycle figure](images/workflows/tutorscript-instructional-cycle.svg) traces an authored-start path and illustrates multiple-choice, cloze, and true/false turns. The answer panels repeat the full questions to make the submitted choices visible. [Download the figure as a PDF](images/workflows/tutorscript-instructional-cycle.pdf)

## Instructional moves and assistance

A production's conditions include the target's exact category. Five transitions can start or continue an expectation, start or continue a misconception, or interrupt an expectation to repair a misconception. Four compositions, four response formats, and seven categories produce 112 instructional combinations and 560 automatic productions.

Complete-move assistance is the sum of the instructional composition effect and the question response format effect, both in logits. Text is the reference format with an effect of zero.

| Instructional composition | Effect | Question response format | Effect |
| --- | ---: | --- | ---: |
| Question only | 0 | Text | 0 |
| Explanation + question | 1 | Cloze | 0.25 |
| Explanation + written example/comparison + question | 2 | Multiple choice | 0.5 |
| Explanation + visual support + question | 2 | True/false | 0.75 |

For example, an explanation followed by a cloze question contributes 1.25 logits of assistance.

Initial estimated knowledge and its floor are 0.2. The optimal efficiency threshold (OET) is fixed at 0.8, and selection temperature is 0.2. On the selected target, an eligible move has

`utility = -abs(expectancyLogit + assistance - logit(0.8))`

and Boltzmann selection probability

`exp(utility / T) / sum(exp(eligibleUtility / T))`.

The implementation subtracts the highest utility before exponentiation for numerical stability; this does not change the probabilities. `expectancyLogit` is the history-derived, floored learner estimate. Adding assistance to that estimate and taking the inverse logit gives the expected success probability. Selection temperature `T` is separate from LLM generation temperature. A lower positive temperature concentrates probability on the highest utility, while a higher temperature spreads it across alternatives. Exact utility ties receive equal probability, and zero temperature is rejected. The policy has no OET ramp or salience term.

The agent compares activations for one target. The student menu offers the four compositions and four response formats as separate choices, for 16 combinations. KC navigation is a separate choice. The authored policy determines who chooses the move for the session. The [worked production](AutoTutor-Prompt-Production-Rule) shows the exact conditions and effects for both policies.

### Interpreting the learner estimate

The history-derived estimate uses expectation coverage for an expectation and `1 − supportStrength` for a detected misconception. An observation records the new oriented logit minus the previous raw sum. Selection applies the 0.2 floor after summing observations; flooring each change would distort later gains. Probabilities are bounded to [0.0001, 0.9999] for the logit calculation.

The passive expectation diagnostic takes the inverse logit of the sum of recorded expectation-logit changes. With no diagnostic history it is 0.5; the competitive selector starts at 0.2. Interpret an estimate in the context of the policy that uses it.

## Questions and instructional support

Cloze uses a text response box with exactly one uniform `_____` blank for a substantive word or short phrase. It has no word bank or fixed exact-match key. The missing content should require understanding, with sufficient context and without grammatical or answer-length clues. Prefer an end-position blank when natural, and specify numerical units and precision when relevant.

A meaningful completion can demonstrate the statement's relationships or conditions. Assessment credits that contextual meaning, while distinguishing it from independently constructing an explanation. The typed response is learner evidence; the supplied stem is context. Equivalent wording and ordinary typos are allowed. There is no fixed cloze ceiling, multiplier, or automatic full-credit rule.

True/false presents one proposition and exactly two buttons: `true`/True, then `false`/False. Their order is fixed. Avoid compound claims, double negatives, ambiguous qualifiers, and wording tricks. False statements should reflect plausible conceptual errors. Generation requests varied truth values without prescribing an alternating sequence or a separate balancing controller. Selecting False rejects the displayed claim; it does not establish every possible alternative. Answer-key correctness and semantic KC coverage are distinct.

These authoring principles draw on [Waterloo's assessment guidance](https://uwaterloo.ca/centre-for-teaching-excellence/catalogs/tip-sheets/exam-questions-types-characteristics-and-suggestions) and the completion and true/false sections of the [Kansas Curriculum Center guide](https://www.vet.k-state.edu/academics/clinical-sciences/docs/writing-test-questions.pdf). Structural validation checks the blank and binary-answer contracts; reviewers must still judge item quality.

Multiple-choice labels must be complete, concise, conceptually distinct plain text within the 240-character limit. Put shared wording in the stem and rewrite options to fit instead of truncating them. Option order is randomized for each assignment using stable hash ranks of the assignment identity and option IDs. History retains that ordered list, its labels, and answer key; reload preserves it. Submission binds to an option ID, not its position. The shared catalog retains its own original ordering.

Generated and retrieved questions use the same format-specific validation and matching. Saved move identities preserve the actual response format through scoring, retry, and reload. A defective library item can be excluded from future reuse without rewriting a saved conversation.

### Presenting a complete move

A move appears in explanation, support, question order, with only the question asking for a response. Explanations remain unframed. Other support is framed, including text-based worked examples, comparisons, tables, and images. Worked examples use **Worked Example**; comparisons may use **Comparison**. Other support can have a concise heading naming its instructional form. Images have no displayed caption or title, though labels needed to interpret the image remain within it. Compact frames and application theme styles keep the support readable.

An isomorphic question varies the givens while preserving the relationship the learner must use. Review generated figures for meaningful labels, quantities, and geometry before accepting them for reuse.

## Mathematical notation

Explanations, written support, question stems and tutor feedback support LaTeX
through KaTeX. Write inline expressions as \(x^2\) and displayed equations as
\[\hat\theta \pm z\times SE\]. These delimiters must be escaped in a JSON
string, for example "\\(x^2\\)". In a Markdown table, use \vert for a
mathematical vertical bar so it is not mistaken for a column separator.

Math is typeset when the lesson or a saved library preview is displayed. The
stored text and downloaded history retain the original notation. Existing saved
formulas with intact delimiters therefore render on reload without rewriting
learner records. Ordinary Markdown code blocks remain literal; dollar signs in
prices do not begin a formula. Learner responses and answer-option labels remain
plain text; use readable Unicode notation in those labels.

The renderer supplies accessible MathML as well as visual notation and bundles
its fonts locally. Model-supplied HTML retains its existing restrictions; math
commands cannot embed remote media or arbitrary HTML attributes. Unsupported or
invalid expressions display a localized error with their escaped source while
the rest of the conversation remains usable.

## Assessment and feedback

The categorized assessor considers up to four expectations, including the current KC and its strongest graph neighbors, plus up to four misconceptions ranked by embedding similarity. An active misconception remains within that budget. Progressive scaffolding evaluates the full authored rubric in one request.

Coverage represents the fraction of minimum distinct substantive authored requirements demonstrated: 0 is none, 0.5 is half, and 1 is all. Requirements are weighted equally. A relation's participants, roles, and direction form one requirement; merely naming a participant does not partially establish an unresolved defining connection. Examples and restatements add no requirements. This is an explicit judgment rubric, not an empirically calibrated measurement scale.

The evaluator determines which requirements the question elicited and credits the tested meaning of a correct contextual answer. It must not demand an unrequested justification or infer untested parts of the KC. Response-format safeguards apply when that format occurs in the current response or retained dialogue.

Evidence summaries preserve demonstrated and unresolved requirements. The evaluator receives the same retained lists used for question generation, carries earlier demonstrations forward, and adds newly resolved requirements. A learner need not repeat earlier demonstrations on every turn. Omission alone does not make a requirement unresolved again, and the evaluator infers an initial decomposition only when none is retained.

KC summaries contain demonstrated and unresolved requirements; incorrect claims belong to misconception summaries. Output omits unaddressed targets, preserving their existing scores and evidence. Returned entries must support or contradict selected targets and cite the learner's actual response. Quotations are checked for source attribution and retained as response/character-span references when evidence changes. Subsequent instruction uses the evidence summaries.

### What the assessor sees

Assessment requests include questions, learner answers, conversational feedback, and selected KC/misconception identities and propositions with accumulated descriptive evidence. They omit explanation/support prose, media metadata, library references, and lesson background. Full instruction remains in lesson history for display and resumption. Compact request indexes retain their link to the original learner responses.

Assessment is saved before credit is shown. In the agent condition, feedback and preparation of the next instruction may overlap, but the next instruction's completed display and persistence wait for saved feedback. Student choice menus follow feedback. The [developer persistence contract](Developer-Reference-Guide#durable-sparc-responses-and-assessments) explains atomic score/evidence writes and recovery.

### When the lesson completes

After an assessment, the categorized agent checks whether any eligible instructional candidates remain. The student policy checks whether any expectation remains below its goal or any misconception remains eligible. Both save the completion state and present pending feedback. The progressive scaffolding turn limit does not end a categorized lesson. Use the completion evidence for the configured policy when interpreting a session.

## Conversation and progress

The student guide explains [SPARC responses, choices, feedback colors, progress, and recovery](Student-Overview#learning-with-a-sparc-tutor). Use that shared guide when preparing learners.

Authors control KC headings and transition bridges through [turn orientation](AutoTutor-Sessions#sparc-turn-orientation). Orientation uses the accepted decision and saved coverage to supply navigation context. Its outputs describe presentation and orientation state.

## Saving answers and resuming a lesson

Accepted responses, assessments, decisions, and generated components are saved at distinct checkpoints. Resume reuses accepted work and completes missing work under the same identities. This guarantee starts when the server stores a submission; it does not cover unsubmitted typing or a request that never reached the server. See the [student recovery instructions](Student-Overview#returning-after-an-interruption) and [developer persistence contract](Developer-Reference-Guide#durable-sparc-responses-and-assessments) for their respective workflows.

After an administrator revises a component, a new lookup can use the current catalog content. A turn with saved text or choices replays those saved values. A saved figure reference loads the current raster for that asset ID, including an in-place replacement. If an interrupted turn has an accepted library decision but has not saved its presentation, recovery checks that the current content still matches the accepted version. A text change can stop that recovery with a saved-content error. When a saved turn's component has been deleted, its slot displays **Administrative removal**. The learner's history and model values are retained. [Library curation](Admin-Reference#shared-instructional-content-library)

## Composing and saving instruction

Explanation and requested support are composed together in one structured AI response. Written support is finished in that response. Visual support supplies the matching brief and description for media retrieval or image generation. The practice question is generated separately using the completed explanation and actual support.

The library stores the result as one matched `instruction`: `text` contains its explanation and optional `support` contains companion text, heading, and media reference. Replaying a saved instruction preserves that pairing. [Composition checkpoints](Developer-Reference-Guide#instruction-composition-checkpoints) describe how interrupted generation retains completed work.

The [learner profile](Profile-and-Account-Menu#learning-profile) and [teacher persona](AutoTutor-Sessions#teacher-persona) guide wording and examples. The assessor and move-selection rules receive neither persona.

## Finding reusable instruction

Each new turn skips library candidates with instruction, questions, or visuals already accepted or shown in the current run. A new explanation paired with a previously used figure is skipped too. Resuming a lesson keeps these exclusions, and retrying a saved turn restores its accepted content. Starting the lesson from the beginning opens a fresh run in which previously used content is eligible again.

Library context records requested reading level, language, support kind, components, and personas for inspection. These describe the generation request rather than measuring the output. Persona descriptions contribute to the instructional-need embedding for text and visuals. Optional persona context leaves older serialized inputs and vectors compatible; it does not invent attributes for existing records.

Reading level, language, support/composition labels, and personas do not independently filter candidates, partition indexes, rerank results, or reject a selected result. Retrieval retains component-type and question-format boundaries, compatible vectors, lesson authorization, and asset availability.

| Reusable content | Minimum cosine similarity |
| --- | ---: |
| Matched instruction | 0.95 |
| Question of the required response format | 0.95 |
| Images and video passages in their combined search | 0.95 |

The browser ranks compatible candidates by similarity, breaking ties by entry ID. The server checks content and the required medium in score order. Candidates already used in the run, removed, incomplete, or incompatible yield to the next qualifying candidate. Generation begins after eligible matches are exhausted. A service failure interrupts the turn.

Visual search ranks compatible images and videos together after the brief is available. Requested image and cataloged video languages remain descriptive. Feedback and evaluation are never retrieved or published as reusable content. Each new learner answer is evaluated fresh; feedback is generated for that answer using its saved assessment and actual question. Client and server library operations reject both kinds. Resuming the same answered trial restores its accepted assessment and feedback from learner history without rescoring or regenerating them. Historical feedback library entries remain available for inspection, but cannot be selected for a new answer.

See [Shared instructional content library](Admin-Reference#shared-instructional-content-library) for inspection and curation, and [search and publication](Developer-Reference-Guide#instruction-library-search-and-publication) for browser indexes, publication, and decision persistence.

## Images and video passages

Image generation uses the configured SPARC image boundary: GPT-6.1 Sol (`openai/gpt-6.1-sol`) invokes OpenRouter's `openrouter:image_generation` tool for GPT Image 2.5 Sunburst (`openai/gpt-image-2.5-sunburst`), Medium quality, PNG output. The controller is pinned to OpenAI, with provider fallback and response storage disabled and one tool call. Exactly one completed raster result is required. The dialogue model remains account-configured.

New image searches use compatible Sunburst entries. Previously saved images and accepted learner decisions remain readable. The actual returned resource grounds instruction and the question; a video transcript cannot establish unseen visual details. An interrupted image request retains its saved brief. The lesson-authorized resolver shares the authenticated OpenRouter rate limit.

Instruction uses the prepared video catalog; it does not perform live video search, transcript segmentation, visual inspection, or frame analysis. Administrators prepare assets using the [video catalog workflow](Admin-Reference#preparing-a-video-catalog).

The player presents the stored interval with native controls and captions. A playback failure appears inline. See [Saving answers and resuming a lesson](#saving-answers-and-resuming-a-lesson) for the effects of later catalog changes.

## Lesson access

Authorized learners can use either authored dynamic-instruction policy. Lesson access can come from ownership, explicit sharing, public visibility, a released assignment with its course context, a bound study, or a valid demo session. The server checks access for provider calls, retrieval, own-history writes, and component and media reads. It can resolve the lesson's credentials before any learner history exists.

Editing, curation, deletion, server credentials, unrelated private assets, and other learners' records have their own ownership or administrative restrictions. The [public demo account contract](Public-Demos#launch-and-account-contract) covers demo expiry and provider request limits.
