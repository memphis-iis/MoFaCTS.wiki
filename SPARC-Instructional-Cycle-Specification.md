# SPARC Instructional Cycle

A categorized SPARC lesson starts with an expectation, presents instruction, assesses the learner's answer, and chooses what to teach next. The agent and student conditions share the same targets, response formats, and assessment rules. They differ in who chooses the instructional move. For the seven KLI categories, see [Knowledge component categories](SPARC#knowledge-component-categories).

[Target progression](#target-progression) · [Moves and assistance](#instructional-moves-and-assistance) · [Question design](#questions-and-instructional-support) · [Assessment](#assessment-and-feedback) · [Reusable instruction](#finding-reusable-instruction) · [Media](#images-and-video-passages) · [Access](#lesson-access)

## Target progression

A categorized page requires one `dialogue.source.topic`. During upload, the server embeds expectation text with `google/gemini-embedding-001` and constructs its relationship graph. The first instruction or choice menu appears before any assessed learner turn.

Authors can set `unit.sparcsession.startingKC` to the exact expectation `clusterKC` identity. Upload then computes a maximum-weight Hamiltonian path through the complete graph, with that KC fixed first. There is no relationship cutoff. The HiGHS solver uses integer weights at six-decimal precision and adds subtour cuts until it proves an optimal path. It runs in a disposable server worker; a failed or unproved solve stops upload.

The server saves `kcGraph.chain` facts keyed by starting KC. Different unit starts on the same page receive separate paths. Packages cannot supply `kcGraph.*` facts or relationship weights, and exports omit generated graph facts. The TDF setting is the authored start. An absent, incomplete, or mismatched generated chain is an error.

During practice, the next target is the first KC on that path below the coverage criterion, normally 0.8. Incidental credit can therefore skip a KC already covered. An unfinished active cycle continues, and misconception repair has priority. Student next-KC navigation follows the chain. Resume reconstructs coverage from saved history and scans the same path while retaining accepted decisions.

Without a configured start, the first target is the most central expectation, with stable target ID breaking ties. Subsequent automatic ranking combines frontier (0.5), coherence (0.3), and centrality (0.2), then subtracts remaining instructional need from that structural score. The preceding expectation is the relationship anchor, including when it has just met criterion. During a misconception interruption, the anchor remains the most recent KC from saved instruction. Active cycles and misconception priority still apply. The student's explicit next-KC choice follows authored-list order when no generated chain is configured.

## Instructional moves and assistance

A production's conditions include the target's exact category. Five transitions can start or continue an expectation, start or continue a misconception, or interrupt an expectation to repair a misconception. Four compositions, four response formats, and seven categories produce 112 instructional combinations and 560 automatic productions.

Each table entry gives the assistance, in logits, of the complete move.

| Instructional composition | Text response | Cloze | Multiple choice | True/false |
| --- | ---: | ---: | ---: | ---: |
| Question | 0.5 | 0.75 | 1.0 | 1.25 |
| Explanation + question | 1.5 | 1.75 | 2.0 | 2.25 |
| Explanation + written example/comparison + question | 2.5 | 2.75 | 3.0 | 3.25 |
| Explanation + visual support + question | 2.5 | 2.75 | 3.0 | 3.25 |

Initial estimated knowledge and its floor are 0.2. The optimal efficiency threshold (OET) is fixed at 0.8, and selection temperature is 0.2. On the selected target, an eligible move has

`utility = -abs(expectancyLogit + assistance - logit(0.8))`

and Boltzmann selection probability

`exp(utility / T) / sum(exp(eligibleUtility / T))`.

The implementation subtracts the highest utility before exponentiation for numerical stability; this does not change the probabilities. `expectancyLogit` is the history-derived, floored learner estimate; assistance comes from the table. The inverse logit of their sum is the corresponding expected success probability. Selection temperature `T` is separate from LLM generation temperature. A lower positive temperature concentrates probability on the highest utility, while a higher temperature spreads it across alternatives. Exact utility ties receive equal probability, and zero temperature is rejected. The policy has no OET ramp or salience term.

The `dynamic-instruction-agent-v2` policy compares eligible moves automatically. Under `dynamic-instruction-student-v2`, the student chooses composition and response format directly. The [worked production](AutoTutor-Prompt-Production-Rule) shows their exact conditions and effects. [TutorScript](Introduction-to-TutorScript#autotutor-instructional-control) also describes the separate progressive-scaffolding policy.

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

## Assessment and feedback

The categorized assessor considers the current KC, its three strongest graph neighbors, and up to four misconceptions ranked by embedding similarity. An active misconception remains within that budget. Progressive scaffolding instead evaluates the full authored rubric in one request.

Coverage represents the fraction of minimum distinct substantive authored requirements demonstrated: 0 is none, 0.5 is half, and 1 is all. Requirements are weighted equally. A relation's participants, roles, and direction form one requirement; merely naming a participant does not partially establish an unresolved defining connection. Examples and restatements add no requirements. This is an explicit judgment rubric, not an empirically calibrated measurement scale.

The evaluator determines which requirements the question elicited and credits the tested meaning of a correct contextual answer. It must not demand an unrequested justification or infer untested parts of the KC. Response-format safeguards apply when that format occurs in the current response or retained dialogue.

Evidence summaries preserve demonstrated and unresolved requirements. The evaluator receives the same retained lists used for question generation, carries earlier demonstrations forward, and adds newly resolved requirements. A learner need not repeat earlier demonstrations on every turn. Omission alone does not make a requirement unresolved again, and the evaluator infers an initial decomposition only when none is retained.

KC summaries contain demonstrated and unresolved requirements; incorrect claims belong to misconception summaries. Output omits unaddressed targets, preserving their existing scores and evidence. Returned entries must support or contradict selected targets and cite the learner's actual response. Quotations are checked for source attribution and retained as response/character-span references when evidence changes. Subsequent instruction uses the evidence summaries.

### What the assessor sees

Assessment requests include questions, learner answers, conversational feedback, and selected KC/misconception identities and propositions with accumulated descriptive evidence. They omit explanation/support prose, media metadata, library references, and lesson background. Full instruction remains in lesson history for display and resumption. Compact request indexes retain their link to the original learner responses.

Assessment is saved before credit is shown. In the agent condition, feedback and preparation of the next instruction may overlap, but the next instruction's completed display and persistence wait for saved feedback. Student choice menus follow feedback. The [developer persistence contract](Developer-Reference-Guide#durable-sparc-responses-and-assessments) explains atomic score/evidence writes and recovery.

## Conversation and progress

The student guide explains [SPARC responses, choices, feedback colors, progress, and recovery](Student-Overview#learning-with-a-sparc-tutor). Use that shared guide when preparing learners.

Authors control KC headings and transition bridges through [turn orientation](Content-Creation-Reference-Tables#sparc-turn-orientation). Orientation provides navigation context and does not contribute assessment evidence or alter target selection, scoring, or advancement.

## Saving answers and resuming a lesson

Accepted responses, assessments, decisions, and generated components are saved at distinct checkpoints. Resume reuses accepted work and completes missing work under the same identities. This guarantee starts when the server stores a submission; it does not cover unsubmitted typing or a request that never reached the server. See the [student recovery instructions](Student-Overview#returning-after-an-interruption) and [developer persistence contract](Developer-Reference-Guide#durable-sparc-responses-and-assessments) for their respective workflows.

## Composing and saving instruction

Explanation and requested support are composed together in one structured AI response. Written support is finished in that response. Visual support supplies the matching brief and description for media retrieval or image generation. The practice question is generated separately using the completed explanation and actual support.

The library stores the result as one matched `instruction`: `text` contains its explanation and optional `support` contains companion text, heading, and media reference. Replaying a saved instruction preserves that pairing. [Composition checkpoints](Developer-Reference-Guide#instruction-composition-checkpoints) describe how interrupted generation retains completed work.

The [learner profile](Profile-and-Account-Menu#learning-profile) and [teacher persona](Content-Creation-Reference-Tables#teacher-persona) guide wording and examples. The assessor and move-selection rules receive neither persona.

## Finding reusable instruction

A new turn may reuse previously saved instruction, a question, feedback, or a visual. Prior presentations remain in history and do not narrow the search. Each new presentation has its own decision and event identity; a retry restores the accepted content.

Library context records requested reading level, language, support kind, components, and personas for inspection. These describe the generation request rather than measuring the output. Persona descriptions contribute to the instructional-need embedding for text and visuals. Optional persona context leaves older serialized inputs and vectors compatible; it does not invent attributes for existing records.

Reading level, language, support/composition labels, and personas do not independently filter candidates, partition indexes, rerank results, or reject a selected result. Retrieval retains component-type and question-format boundaries, compatible vectors, lesson authorization, and asset availability.

| Reusable content | Minimum cosine similarity |
| --- | ---: |
| Matched instruction | 0.95 |
| Question of the required response format | 0.95 |
| Feedback | 0.975 |
| Images and video passages in their combined search | 0.95 |

The browser ranks compatible text candidates by similarity, breaking ties by entry ID. The server checks content and the required medium in score order. Removed, incomplete, or incompatible candidates yield to the next qualifying candidate. Generation begins after eligible matches are exhausted. A service failure interrupts the turn.

Visual search takes one local maximum across compatible images and videos after the brief is available. Requested image language is descriptive; a video's cataloged language is likewise not an independent eligibility filter. A question previously seen by the learner remains eligible on a later turn. Feedback retrieval includes the answered question and learner answer.

See [Shared instructional content library](Admin-Reference#shared-instructional-content-library) for inspection and curation, and [search and publication](Developer-Reference-Guide#instruction-library-search-and-publication) for browser indexes, publication, and decision persistence.

## Images and video passages

Image generation uses the configured SPARC image boundary: GPT-6.1 Sol (`openai/gpt-6.1-sol`) invokes OpenRouter's `openrouter:image_generation` tool for GPT Image 2.5 Sunburst (`openai/gpt-image-2.5-sunburst`), Medium quality, PNG output. The controller is pinned to OpenAI, with provider fallback and response storage disabled and one tool call. Exactly one completed raster result is required. The dialogue model remains account-configured.

New image searches use compatible Sunburst entries. Previously saved images and accepted learner decisions remain readable. The actual returned resource grounds instruction and the question; a video transcript cannot establish unseen visual details. An interrupted image request retains its saved brief. The lesson-authorized resolver shares the authenticated OpenRouter rate limit.

Instruction uses the prepared video catalog; it does not perform live video search, transcript segmentation, visual inspection, or frame analysis. Private incomplete supported prompts retain their image-only behavior. Administrators prepare assets using the [video catalog workflow](Admin-Reference#preparing-a-video-catalog).

The player presents the stored interval with native controls and captions. A playback failure appears inline. Administrative deletion prevents reuse and shows **Administrative removal** when saved content is reopened, while retaining the learner's records.

## Lesson access

Both dynamic-instruction policies require server-verified lesson access through enrollment, released assignments, experiment membership, or authorized demo access. Course execution carries its durable assignment context. Authentication, a client policy label, or a retained history row alone does not authorize execution. Administrators can test authored lessons.

Runtime provider calls, own-history writes, retrieval, components, and media reads enforce that access. Editing, curation, deletion, server credentials, unrelated private assets, and other learners' records retain their separate ownership or administrative restrictions. The server resolves lesson credentials even for a fresh session without prior history.

Automatic demos and directly provisioned participants in server-marked demo lessons expire after 24 hours and share a limit of 60 AI calls per hour per account and IP. Ordinary enrolled learners are not demo accounts.
