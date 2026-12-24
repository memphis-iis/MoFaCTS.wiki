# SPARC Instructional Cycle

A categorized SPARC lesson starts with an expectation, presents instruction, assesses the learner's answer, and chooses what to teach next. The agent and student policies share target categories, response formats, and assessment rules. The agent selects an eligible move. The student chooses from the menu. [Knowledge component categories](SPARC#knowledge-component-categories)

[Target progression](#target-progression) · [Moves and assistance](#instructional-moves-and-assistance) · [Question design](#questions-and-instructional-support) · [Assessment](#assessment-and-feedback) · [Reusable instruction](#finding-reusable-instruction) · [Media](#images-and-video-passages) · [Access](#lesson-access)

## Learning preview

Enable `sparcsession.learningPreview: true` on either categorized policy. Leaving preview off preserves the usual evidence-based learner model and immediate student selection.

In agent-controlled Learning Preview, the active turn shows **Best Case** and **Worst Case** together below its heading and progress line. The crown and 80% label share one line above the criterion marks on both bars. Each row shows the projected probability and signed change in percentage points. The bars appear when the question is ready, scroll with the conversation and disappear on submission. Human and simulated learners see the same projection.

In student-controlled preview, the menu shows one projection at a time. Switching cases does not submit a response. Choices remain provisional until **Confirm**.

Both policies calculate mastery from assessed ability plus the selected move's assistance in logits. Best Case and Worst Case add the format's respective correct and incorrect increments to that baseline before converting to percentages. Hatching extends forward for gains and backward for losses. Changes are percentage-point differences from the assisted baseline.

The actual award remains format/outcome dependent: text 2.8/1.4, cloze 2.1/1.05, multiple choice 1.4/0.7 and true/false 0.7/0.35 (correct/incorrect logits). The eight parameters are independent. AI evaluation supplies correctness for human answers. Accumulated knowledge starts at logit(0.2) and still owns progress/completion; assistance does not alter the stored award. Appearance uses the central theme, with localized labels and accessible case/criterion descriptions.

For both human and simulated learners, Learning Preview uses earlier tutor questions and the current target’s earlier explanations and support to vary new teaching material. Generation and library searches omit learner answers, answer-specific feedback, assessment summaries and scores. The controller still uses progress to decide what to teach next. Human assessment and feedback still use the actual response. Outside Learning Preview, the selected target’s assessment summary continues to guide teaching and library matching.

### Student simulator

1. Open a categorized learning preview unit as an administrator and select **Student simulator**. The setup panel takes the place of the conversation and pauses the learner’s clock. Select **Close** or press **Escape** in the panel to return to the same conversation.
2. Choose **New mock user**. Leave both personas blank or open **Student and teacher personas (optional)** to describe either or both. Set the student model and one base probability per KC, then select **Start simulation**. Each new run creates a separate user in the database and starts at the beginning of the lesson. Mock users have no sign-in credentials.
3. The setup panel collapses. Watch the simulated student’s questions, responses and feedback in the lesson. The run advances automatically until mastery. Select **Pause** to stop after the current step, then **Run automatically** to continue or **Choose move** and **Answer question** to advance one step at a time.
4. The panel below the conversation shows the answer count, assistance, probability of a correct response, latest gain and proficiency. Expand **Run details and history** to compare actual proficiency with SPARC’s estimate for every KC, review individual trials or select **Download JSON** to save the initial probabilities, results, current proficiency values and SPARC history. Each trial includes the question ID and [library sources](Data-Output#sparc-library-sources) for the instruction, question and figure when available.
5. **Exit simulation** returns to the learner’s own conversation and stops automatic playback. To resume, open **Student simulator** under the same administrator account in the same preview lesson and select the saved mock user. The run opens paused.

For a batch, set **Number of simulated students** before starting. The default is one. Each student begins with the same probabilities and personas and a new mock account. The browser waits for mastery and the final saved turn before starting the next student. Later students can reuse content created by earlier students. Keep the tab open and the computer awake. Embedding and generation charges can accumulate across students.

The panel shows the current student number and batch size. **Pause** suspends playback after the current step. **Stop batch** returns to the learner conversation and preserves saved progress. After an interruption, select the highest numbered student for that batch in the mock user list and choose **Resume batch**. Earlier students remain available for review and individual JSON downloads. The panel shows **Batch complete** after the last student finishes.

The browser runs the simulator. The server records each transition under the mock user in the same history collection as learner data. Mock users and their history rows carry `isMockUser: true`. Standard operational queries exclude these rows. Use [Data Download](Data-Output#choose-what-to-download) for owned lesson histories. Filter `CF (Mock User)` to 1 for simulations or 0 for human learners. In a raw MongoDB analysis, use `{ isMockUser: { $ne: true } }` to retain real users including older records without the field. Use `{ isMockUser: true }` for simulations alone. Join `history.userId` to `users._id` for the initial KC probabilities in `sparcMock.initial`, stored as pairs of KC ID and probability.

Each simulation starts with blank personas, independent of your learning profile and the lesson’s teacher. Both roles accept traits, abilities and experiences. Students also have personal interests, and teachers have a teaching style. Enter one fictional description per line, up to eight per field and 240 characters per description. The AI tutor receives these descriptions, and the shared library can retain them.

The database stores the requested personas in `sparcMock.personas`. **Download JSON** includes the same settings in `personas`. An empty object means both roles were blank. Earlier runs where settings were never recorded export `null` and use blank personas on continuation. Start a new mock user to change settings.

Personas guide wording, examples and embedding searches. The shared library can reuse an item originally generated with another persona. For comparisons, check the generated or retrieved source in each saved component’s `primitiveReference`. Persona descriptions do not change move selection, proficiency, correctness probabilities or learning gains.

#### Student model and modeled time

The three settings apply to every KC and every student in the batch. They are saved in `sparcMock.model`. Leave the defaults in place to reproduce the original simulation.

| Setting | Default | Effect |
| --- | ---: | --- |
| Student proficiency (logits) | 0 | Adds the same offset to each KC’s starting logit. Negative values lower proficiency. |
| Learning-rate multiplier | 1 | Multiplies the student’s gain on every answer. Zero holds actual proficiency constant. |
| Assistance discount | 0 | Both SPARC and the simulated student divide the base gain by `1 + discount × instructional assistance`. |

The simulator bounds each base probability between 0.0001 and 0.9999 before converting it to logits and adding the proficiency offset. **Initial** shows the adjusted starting probability. The probability of a correct response is `logistic(actual KC logit + move assistance + format assistance)`. Format and correctness determine the base gain. At a discount of 0.5 and multiplier of 1, a student retains the full gain with a question alone, two thirds with an explanation and half with an explanation plus an example or visual.

SPARC starts its own estimates at 20% and advances at 80% estimated mastery. The tracer and the Best Case and Worst Case bars use the same assistance discount as the student. Only the student uses the proficiency offset and learning-rate multiplier. For example, with a 0.5 discount and a 0.75 multiplier, an explanation plus an example gives SPARC 50% of the base gain and the student 37.5%. Previously saved assessments retain their original gains.

In student-controlled Learning Preview, **Menu strategy** determines which offered move the simulator selects on the current KC. **Random** (the default) samples uniformly. **Unassisted short answer** always chooses a text question without instruction. **Maximum success** chooses the most assistance, sampling uniformly among ties. The current ties are true/false with an explanation and either a written or a visual example. The simulator advances at estimated mastery. Agent control uses the regular competition.

**Expected time** is SPARC’s forecast before the student answers. SPARC uses its own KC estimate and the assistance from the planned instruction and question format to predict the probability of an error. It adds 10 seconds times that probability to the planned activity time. For example, a question alone with a 20% predicted chance of success takes 18 seconds on average. The forecast is available under both preview policies. Neither currently uses time to choose moves.

**Modeled time** starts at 10 seconds per question alone, 20 seconds with text instruction (including a written example), or 30 seconds with a visual or table. Each incorrect answer adds 10 seconds of review. For example, a question with a table takes 30 seconds if correct and 40 seconds if incorrect. Each trial in **Run details and history** shows its modeled time and the student and SPARC gains. Modeled time does not affect knowledge tracing, instructional selection, playback speed or recorded response timestamps. Reopening a run preserves its saved times and gains. Older histories show no total when modeled time was never recorded.

The simulator uses the [same shared library](#finding-reusable-instruction) as real learners. It looks up instruction and questions separately. If no usable match qualifies, SPARC generates and saves the missing content for future runs, including real lessons. The mock run keeps its own record of which items it has used. Embedding and generation can incur provider charges through the signed-in account.

SPARC generates the answer with the question in the same call for both regular lessons and Learning Preview. The shared library stores the answer separately from the visible question. The answer has no role in embedding search.

After drawing correctness, the simulator selects the keyed option or submits the reference answer. For cloze it submits only the missing text. A miss leaves a typed response blank, selects the opposite true/false value or samples uniformly among the incorrect multiple-choice options. SPARC saves the response, result and brief feedback in the mock student’s history. The sampled result determines the gain without another model call. **Progress** counts each assessed answer as one turn, including a blank miss. Choosing a move does not add a turn.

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

With preview off, the history-derived estimate uses expectation coverage for an expectation and `1 − supportStrength` for a detected misconception. An observation records the new oriented logit minus the previous raw sum. Selection applies the 0.2 floor after summing observations; flooring each change would distort later gains. Probabilities are bounded to [0.0001, 0.9999] for the logit calculation.

The passive expectation diagnostic takes the inverse logit of the sum of recorded expectation-logit changes. With no diagnostic history it is 0.5; the competitive selector starts at 0.2. Interpret an estimate in the context of the policy that uses it.

## Questions and instructional support

Cloze uses a text response box with exactly one uniform `_____` blank for a substantive word or short phrase. It has no word bank or fixed exact-match key. The missing content should require understanding, with sufficient context and without grammatical or answer-length clues. Prefer an end-position blank when natural, and specify numerical units and precision when relevant.

A meaningful completion can demonstrate the statement's relationships or conditions. Assessment credits that contextual meaning, while distinguishing it from independently constructing an explanation. The typed response is learner evidence; the supplied stem is context. Equivalent wording and ordinary typos are allowed. There is no fixed cloze ceiling, multiplier, or automatic full-credit rule.

True/false presents one proposition and exactly two buttons: `true`/True, then `false`/False. Their order is fixed. Avoid compound claims, double negatives, ambiguous qualifiers, and wording tricks. False statements should reflect plausible conceptual errors. Generation requests varied truth values without prescribing an alternating sequence or a separate balancing controller. Selecting False rejects the displayed claim; it does not establish every possible alternative. Answer-key correctness and semantic KC coverage are distinct.

These authoring principles draw on [Waterloo's assessment guidance](https://uwaterloo.ca/centre-for-teaching-excellence/catalogs/tip-sheets/exam-questions-types-characteristics-and-suggestions) and the completion and true/false sections of the [Kansas Curriculum Center guide](https://www.vet.k-state.edu/academics/clinical-sciences/docs/writing-test-questions.pdf). Structural validation checks the blank and binary-answer contracts; reviewers must still judge item quality.

Multiple-choice labels must be complete, concise, conceptually distinct plain text within the 240-character limit. Put shared wording in the stem and rewrite options to fit instead of truncating them. Option order is randomized for each assignment using stable hash ranks of the assignment identity and option IDs. History retains that ordered list, its labels, and answer key; reload preserves it. Submission binds to an option ID, not its position. The shared catalog retains its own original ordering.

Generated and retrieved questions use the same format-specific validation and matching. Saved move identities preserve the actual response format through scoring, retry, and reload. A defective library item can be excluded from future reuse without rewriting a saved conversation.

### Presenting a complete move

In categorized SPARC conversations, the tutor's explanation and support share one message. The complete question has its own message, including any setup sentences and answer options. A question-only move has one message. Speaker labels appear once per group. Typed and cloze replies appear on the learner side. Multiple-choice and true/false selections stay in their question.

The Theme editor's **Question font** setting changes the question text independently of the body, heading and answer button fonts. The default is Georgia, Cambria, serif.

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

Evidence summaries preserve demonstrated and unresolved requirements. The evaluator receives the retained lists, carries earlier demonstrations forward, and adds newly resolved requirements. A learner need not repeat earlier demonstrations on every turn. Omission alone does not make a requirement unresolved again, and the evaluator infers an initial decomposition only when none is retained.

KC summaries contain demonstrated and unresolved requirements; incorrect claims belong to misconception summaries. Output omits unaddressed targets, preserving their existing scores and evidence. Returned entries must support or contradict selected targets and cite the learner's actual response. Quotations are checked for source attribution and retained as response/character-span references when evidence changes. Outside Learning Preview, subsequent instruction uses the evidence summaries.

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

New image searches use compatible Sunburst entries. Previously saved images and accepted learner decisions remain readable. The actual returned resource grounds instruction and the question. A video transcript cannot establish unseen visual details. An interrupted image request retains its saved brief.

MoFaCTS applies no hourly request cap to signed-in users’ instructional generation, embeddings, library matching or visual resolution. This includes simulations. Lesson permissions, public-demo quotas and the provider’s own limits still apply.

Instruction uses the prepared video catalog; it does not perform live video search, transcript segmentation, visual inspection, or frame analysis. Administrators prepare assets using the [video catalog workflow](Admin-Reference#preparing-a-video-catalog).

The player presents the stored interval with native controls and captions. A playback failure appears inline. See [Saving answers and resuming a lesson](#saving-answers-and-resuming-a-lesson) for the effects of later catalog changes.

## Lesson access

Authorized learners can use either authored dynamic-instruction policy. Lesson access can come from ownership, explicit sharing, public visibility, a released assignment with its course context, a bound study, or a valid demo session. The server checks access for provider calls, retrieval, own-history writes, and component and media reads. It can resolve the lesson's credentials before any learner history exists.

Editing, curation, deletion, server credentials, unrelated private assets, and other learners' records have their own ownership or administrative restrictions. The [public demo account contract](Public-Demos#launch-and-account-contract) covers demo expiry and provider request limits.
