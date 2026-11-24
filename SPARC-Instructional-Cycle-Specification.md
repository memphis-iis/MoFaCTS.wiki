# SPARC Instructional Cycle

A categorized SPARC lesson starts with an expectation, presents instruction, assesses the learner’s answer, and chooses what to teach next. The agent and student conditions share the same targets, response formats, and assessment rules. They differ in who chooses the instructional move. For the seven KLI categories, see [Knowledge component categories](AutoTutor-Sessions#knowledge-component-categories).

[Target progression](#target-progression) · [Moves and assistance](#instructional-moves-and-assistance) · [Assessment and feedback](#assessment-and-feedback) · [Conversation and progress](#conversation-and-progress) · [Saving and resuming](#saving-answers-and-resuming-a-lesson) · [Reusable instruction](#finding-reusable-instruction) · [Media](#images-and-video-passages) · [Access](#lesson-access)

## Target progression

Set `unit.sparcsession.startingKC` to the exact expectation `clusterKC` identity.
Canonical upload embeds expectation text using the existing model, generates the
complete relationship graph, and computes a maximum-weight Hamiltonian path with
that KC fixed as its first endpoint. There is no relationship cutoff. HiGHS solves
integer weights at the graph's existing six-decimal precision and adds subtour
cuts until it proves one optimal path. Solving runs in a disposable server worker.
A failed or unproved solve stops upload; there is no heuristic substitute.

The server saves `kcGraph.chain` facts keyed by starting KC beside the graph. Distinct
unit starts on the same page receive separate generated paths. Packages cannot
supply any `kcGraph.*` facts, and exports omit them. The TDF parameter is the sole
authored start; page resolution carries it into the runtime selection policy.
An absent, incomplete, or mismatched generated chain fails explicitly.

Practice selects the first KC in that path whose coverage is below the existing
criterion (normally 0.8). Incidental credit skips already covered KCs. An active
unfinished cycle stays active; misconception repair retains its priority. The
centrality/frontier/coherence formula does not rank targets in these units. Move
and assistance competition, assessment, and stopping criteria are unchanged.
Student next-KC navigation follows chain order. Resume restores coverage from
existing history and scans the same saved chain; accepted decisions are replayed
unchanged, with no additional progression counter or history rewrite.

Without a configured starting KC, the tutor selects the most central expectation, breaking ties by stable target ID. Upload computes the graph from expectation text using `google/gemini-embedding-001` and rejects supplied graph facts or relationship weights. Categorized lessons require one `dialogue.source.topic`. Startup presents the first instruction or choice menu with zero assessed turns.

Without a configured chain, automatic next-KC ranking uses the preceding KC as its relationship
anchor. The shared controller derives it from the saved expectation cycle, even
when that KC has just met the coverage goal. A misconception interruption retains
the most recent KC from saved tutor instruction. The configured frontier (0.5),
coherence (0.3), and centrality (0.2) terms then contribute to the structural score,
from which remaining instructional need is subtracted. An existing active target
continues under the normal cycle rules, and eligible misconceptions retain their
priority. The student’s explicit next-KC button retains its authored-list behavior.
Resume rebuilds the anchor from existing saved state; it requires no migration
and does not change already accepted decisions.

## Instructional moves and assistance

The selected target’s exact category is a production condition. Five transitions can start or continue an expectation, start or continue a misconception, or interrupt an expectation to repair a misconception. Four compositions, four response formats, and seven categories give 112 instructional combinations and 560 automatic productions. Each table entry is assistance in logits for the complete move.

| Instructional composition | Text response | Cloze | Multiple choice | True/false |
| --- | ---: | ---: | ---: | ---: |
| Question | **0.5** | **0.75** | **1.0** | **1.25** |
| Explanation + question | **1.5** | **1.75** | **2.0** | **2.25** |
| Explanation + written example/comparison + question | **2.5** | **2.75** | **3.0** | **3.25** |
| Explanation + visual support + question | **2.5** | **2.75** | **3.0** | **3.25** |

Initial estimated knowledge and its floor are 0.2. The optimal efficiency threshold (OET) is fixed at 0.8 and selection temperature is 0.2. For an eligible move on the already selected target, `utility = -abs(expectancyLogit + assistance - logit(0.8))`, and its Boltzmann probability is `exp(utility / T) / sum(exp(eligibleUtility / T))`, evaluated with numerically stable softmax. Here `expectancyLogit` is the existing history-derived, floored learner estimate, `assistance` is the complete-move logit value in the table, and `T` is selection temperature, separate from LLM generation temperature. Exact utility ties receive equal probability. There is no OET ramp or salience term.

The categorized policies are `dynamic-instruction-agent-v2` and `dynamic-instruction-student-v2`. The agent compares moves for the selected target. The student chooses the composition and format directly. See [TutorScript](Introduction-to-TutorScript) for the scaffold policies.

### Interpreting the learner estimate

The history-derived estimate uses expectation coverage for an expectation and `1 − supportStrength` for a detected misconception. An observation records the new oriented logit minus the previous raw sum. Selection applies the 0.2 floor after summing observations. Applying the floor to each change would distort later gains. Probabilities are bounded to [0.0001, 0.9999] for the logit calculation.

The passive expectation diagnostic uses the inverse logit of the sum of recorded expectation-logit changes. An empty diagnostic history gives 0.5. The competitive selector starts at 0.2. The estimate used to select a move depends on the lesson’s policy.

## Questions and instructional support

Cloze uses the existing text response box without a word bank or exact-match key. Require exactly one uniform `_____` blank for a substantive word or short phrase. The completion must require understanding the statement, not merely grammar, word shape, or a familiar phrase. Supply clear context, avoid grammatical and answer-length clues, prefer an end-position blank when natural, and specify numerical units/precision when needed.

A correct meaningful completion can demonstrate understanding of the entire statement and its associations, relationships, or conditions. Award the semantic coverage demonstrated in context rather than crediting only the isolated missing word. Distinguish this from independently constructing or explaining the statement. Preserve and cite the actual typed response; the supplied stem is context, not learner-authored text. Accept equivalent wording and ordinary typos. Do not add a fixed cloze ceiling, multiplier, or automatic full-credit rule.

True/false asks for one clear proposition judged with exactly two buttons: `true`/True then `false`/False. This order is fixed and is exempt from MC assignment shuffling. Avoid compound claims, double negatives, ambiguous qualifiers, trivia, and wording tricks. Use plausible conceptual errors for false statements and request varied truth values without predictable alternation; no new truth-balancing controller or correction stage is introduced. False rejects the displayed statement rather than endorsing it or establishing every possible alternative. Correctness remains separate from semantic KC coverage.

The shared instructions use original wording informed by [Waterloo's assessment guidance](https://uwaterloo.ca/centre-for-teaching-excellence/catalogs/tip-sheets/exam-questions-types-characteristics-and-suggestions) and the true/false and completion sections of the [Kansas Curriculum Center guide](https://www.vet.k-state.edu/academics/clinical-sciences/docs/writing-test-questions.pdf). Structural validation enforces the single blank and exact binary answer structure; it does not certify substantive item quality.

Saved move identities identify the format. Typed and selected responses bind to the saved question and retain their actual format in scoring history. Generated and retrieved questions use the same format-specific validation and exact-format matching. Existing saved text and multiple-choice questions retain their content and order. Retry and reload preserve the original format.

Multiple-choice generation requires complete, concise, conceptually distinct plain-text
labels within the existing 240-character bound. Shared wording belongs in the stem;
options must be rewritten to fit rather than cut off. A defective library item can be
excluded from future reuse without rewriting the saved learner conversation.

The library service randomizes multiple-choice option order for each assignment using stable hash ranks of the assignment identity and option IDs. This applies to generated and retrieved questions and reproduces the same order after an interrupted first save. Learner history retains the ordered option list, including its stable IDs, labels, and answer key; the shared catalog's original list is unchanged. Reloads preserve the saved order, including for questions saved before this change. Answer submission remains bound to the option ID rather than its display position.

- Ordinary text explanations remain unframed. Frame other instructional support, including images, worked examples, comparisons, and tables. A worked example or comparison is framed even when its content is text.
- Images stand alone inside their frame, with no displayed caption or title. This does not remove labels within the image that are necessary to understand its content.
- Worked examples have the heading **Worked Example** within the frame.
- Comparisons may have the heading **Comparison**. For tables and other labeled support, the AI may choose a concise heading identifying the kind of information or instructional form presented.
- Headings identify the form, not the subject matter. Assume the surrounding question establishes the topic; avoid repeating that topic in a decorative title.
- Keep frames compact, with modest internal spacing and a small, centered heading where a heading is appropriate, consistent with the existing worked-example presentation.

Each move appears in one tutor bubble in explanation, support, question order. Only the question asks the learner to respond. For an isomorphic question, vary the givens while preserving the relationship the learner must use. Check generated figures for meaningful labels, quantities, and geometry when reviewing them for reuse.

## Assessment and feedback

The categorized assessor considers the current KC, its three strongest graph neighbors, and up to four misconceptions ranked by embedding similarity, retaining an active misconception within that budget. Progressive scaffolding evaluates the full authored rubric in one request.

Assessment descriptions retain demonstrated, incorrect, and unresolved authored
requirements with stable learner-response citations. These are not additional KCs.
The evaluator infers which authored requirements the actual question elicits and credits
the full tested meaning of a correct contextual answer, respecting response format.
It does not demand an unrequested justification or infer untested parts of the KC.
Unresolved descriptions identify specific remaining authored meaning a follow-up could
elicit, using the existing evidence fields and whole-KC coverage rubric.
The assessment prompt consolidates its safeguards into five responsibilities: interpret
the answer in question context; assess accumulated student evidence; distinguish student
evidence from supplied information; report direction and coverage; cite evidence and
identify remaining requirements. Coverage is the represented fraction of the minimum
distinct substantive authored requirements, weighted equally, with 0 none, 0.5 half,
and 1 all. A relation retains its participants, roles, and direction as one requirement;
an unresolved defining connection is unaddressed rather than partial support for naming
a participant. Examples and restatements add no requirements. Response-format safeguards
are included only when that format occurs in the current response or retained dialogue.
This makes the judgment explicit without claiming an empirically calibrated measure.
Only changed evidence is journaled, atomically with the response assessment.

The evaluator receives the exact retained demonstrated and unresolved requirement lists
that guide question generation through the existing `priorEvidence` context. It
reassesses those KC requirements, carries earlier demonstrations forward, and adds
newly resolved requirements to cumulative coverage. The latest answer need not repeat
earlier demonstrations. Requirements do not become unresolved again solely through
omission, and the evaluator must not invent a new decomposition on every turn. An
initial decomposition is inferred only when no retained one exists.

Assessment output omits unaddressed KCs and misconceptions. Missing entries preserve
existing scores and evidence; returned entries must support or contradict selected
targets and cite learner evidence. The current KC plus three strongest neighbors and
the separate four-misconception budget are unchanged. KC summaries contain demonstrated
and unresolved requirements; incorrect claims belong only to misconception summaries.
Subsequent scoring and instruction exclude incorrect-claim fields from KC evidence.
Saved history keeps its existing shape, with an empty incorrect-claims list for new KC
summaries; no history migration is needed. Quotations verify learner-source attribution
and become retained response/character-span references when summaries change. Teaching
uses the summaries rather than these references.

### What the assessor sees

The assessor receives questions, learner answers, conversational feedback, and only
the selected KC/misconception identities and proposition text, with their accumulated
descriptive evidence. Explanation/support prose, media metadata and descriptions,
library references, and lesson background are omitted from assessment requests.
Durable lesson history and resume rendering retain the full instruction. Citation
indexes use the compact history while source-span citations preserve the original
learner response identity locally.

Fixed grading instructions and a fixed response schema preserve reusable prefixes
across KCs and formats. Append-only assessment dialogue comes before changing
target/evidence data. Unknown and duplicate evaluation identities remain rejected
against the selected subset by the evidence reducer. The existing prefix-caching
setting still controls session routing affinity; provider-reported cache reads/writes
are the evidence of actual reuse. Provider cache requirements and expiry still apply,
so stable prefixes do not guarantee hits. No model/provider setting is changed.

Agent feedback and instruction generation overlap after durable assessment.
Authorized SPARC provider calls release the connection's DDP queue before awaiting
provider output, after authentication, quota, and policy-role checks.
A transient `instructional.feedbackStarted` fact permits selection, while the cycle owner gates
instructional persistence/display and turn completion on saved feedback. Student menus
still follow feedback. Resume retains accepted decisions and content. Unchanged model
gains/OET and untouched default expectations create no model-history records; comparison
against model observations preserves recovery after an interrupted write.

## Conversation and progress

Submit and Enter use the same empty-response guard. An empty or whitespace-only
answer leaves the current question and draft unchanged, returns focus through the
existing desktop/touch response-focus policy, and does not start assessment,
generation, history writes, or progress changes. Nonempty answers are captured
before the input clears; failures before acceptance restore the draft. Accepted
turns retain the existing durable recovery contract. Menu and
multiple-choice bindings remain separate, and controller validation still rejects
malformed submissions.

Accepted learner answers retain their review colors during practice and after reload.
Only the selected multiple-choice or true/false option is green for a keyed correct
answer or pink-red for an incorrect one. Text and cloze responses are green if that
response's saved assessment increased any expectation coverage or reduced any
misconception support; otherwise they are pink-red. Any positive gain qualifies,
independently of the controller's meaningful-gain threshold. Pending or unassessed
answers remain neutral. Colors come from each response's own saved assessment;
later progress does not recolor earlier answers, and review never rescores history.


Text-response controls appear inline after the current tutor content only when the
active move requires a typed answer, including cloze. Multiple-choice and true/false
questions end with their answer options. The text field and Submit are hidden during
initialization, generation, instructional menus, recovery, and completion. A newly
active text field receives keyboard focus while the learner is following the latest
content; completion Continue
and recovery controls remain within the conversation. The Progress caption includes
the localized turn count, followed by the expectation and misconception meter rows.

Instructional components arrive in the move's prescribed reading order: explanation,
support, question, omitting components not requested by the selected move. Preparation
and durable saving may occur in another order. Only the available prefix is visible;
ready pieces may appear together without a timed pause. New administrative-removal
checks do not hide already checked components. Removal receipts and earlier-content
links retain their places in the sequence.

The explanation and a figure-loading status may appear while the image loads. The
question and response controls wait until the actual image loads and decodes. Inline
image or content-check failures block later pieces. Video support needs its checked
player shell rendered, not playback or completion. Generation, assessment, saved
identities, and retry/resume checkpoints are unchanged; no migration is required.

Automatic scrolling follows additions and media resizing while the learner is within
48 CSS pixels of the conversation bottom. Scrolling farther up preserves reading
position and keyboard focus; following resumes on return to the bottom. Observers
and scheduled callbacks are cleaned up on unmount.

### Reading the conversation

Instructional prose, comparisons, and tables render as sanitized Markdown, including
GFM tables, in both new and resumed conversations. A whole-document `md` or `markdown`
fence is treated as a Markdown envelope; other fenced code remains a code block.
Saved content is rendered without rewriting history or rescoring answers. Learner
responses and answer-option labels remain plain text. Text cannot load embedded media
or interactive controls; figures continue through the saved-asset renderer.

Conversation tables, lists, headings, and code use the theme's rich-text styling.
Buttons follow theme button dimensions and action states, with primary action colors
for Submit, visible keyboard focus, a separate selected-answer outline, and disabled
styling that does not react to hover.

Tutor outputs now allow tables and comparisons to use the conversation width, while
prose and answer lists keep a comfortable reading measure. Options are start-aligned
and normal-weight with increased line spacing. Tables scroll locally on small screens
instead of squeezing their columns. Nested borders are reduced in favor of spacing
and subtle support backgrounds.

Consecutive outputs from the same speaker share one Tutor or Learner label. For
administrators, each production output has a small asterisk inside its lower trailing
edge. Hover, keyboard focus, or a tap shows its production and selection information
in an overlay; Escape or clicking outside dismisses it. There is no separate Details
row or added vertical padding. Ordinary learners do not receive these diagnostics.
This presentation does not modify saved learning state.

SPARC units omit the left practice-tools menu. The top row keeps the return button
on one line at its natural width. Long lesson titles wrap in the remaining space,
with at most two visible lines, within the header above the learning canvas.

Mobile image gestures use the browser's native scrolling, panning, and zooming. A swipe can start on the image to scroll the conversation, and an enlarged image can be panned left and right. The shared theme must not restrict images to pinch-only gestures.

Learner reply bubbles preserve the response's line breaks without rendering template whitespace as extra lines. While the tutor works, a compact spinner displays its current activity: assessment, feedback, instructional support, explanation, question, or visual support. The progress card overlays the conversation with transparency around its opaque card in both open and closed states. The conversation owns scrolling and the positioning of its descendants, including visually hidden accessibility text; focusing an answer must leave the outer surface stationary, Progress visible in the top right, and the conversation at its available height. Touch devices automatically focus the response region; the learner taps the text field to open the keyboard. Multiple-choice and true/false selections show answer-key correctness immediately while the tutor prepares its assessment and feedback. This immediate review does not write assessment scores or alter instructional progression.

Turn headings and bridges follow the [lesson orientation setting](Content-Creation-Reference-Tables#sparc-turn-orientation). Feedback closes the current turn. Progress retains the count recorded for that turn.

The application uses a dedicated production phase after instructional selection
and a separate generation prompt. That phase cannot change the selected target,
scores, or criterion. The prompt reviews the last five bridges and adjacent
feedback to avoid repeated openings, praise, or generic purpose statements.
Generated bridges are saved with the turn separately from reusable instructional content. Stable
labels and factual progress counts are navigation metadata. Retry and reload
restore accepted output; failures remain visible through existing recovery.
Orientation is excluded from assessment evidence. The authoring field is optional;
it does not change targets, scoring, or advancement criteria.

Orientation mode controls how new text is composed. All modes share the same library
of saved instructions, questions, feedback and visual assets. Earlier text may include
its own introduction. Accepted decisions and saved conversations retain their original output.
An older selected instruction that is only partly generated also finishes under
its saved realization contract, without injecting a new bridge during retry.
The next instructional selection uses the current lesson setting.

## Saving answers and resuming a lesson

Categorized SPARC saves the student's submitted answer before assessment starts.
The existing response event binds the answer to its question and saved instructional
context. Its submission checkpoint adds the learner utterance and locks the response
controls, but does not award credit or advance the assessed-turn count.

Reload restores the accepted answer even if scoring failed or never finished, and
continues assessment from the saved response and pre-response context. Once assessment
is saved, resume reuses it and finishes only missing feedback or instructional work.
Saved questions, support, and decisions retain their existing identities. Retries
do not create another accepted answer; conflicting concurrent writes fail explicitly.

Older assessment-owned answers remain readable without rewriting learner history.
No migration, new TDF setting, or separate recovery store is required. This guarantee
begins when the server stores the submission; it does not cover unsubmitted typing
or a request that never reached the server.

The progress card updates scores and turn count as soon as the assessment batch is durably accepted, while feedback and the next instruction may still be in preparation. Failed assessment writes do not publish credit. Response controls and completion navigation continue to wait for the pending tutor turn to finish.

An interrupted instructional decision restores its accepted assessment context and candidate diagnostics before generating remaining components. Its decision checkpoint owns the decision state, and generated completion records do not repeat that state. Original and resumed executions therefore write identical component and completion records when they overlap; genuinely conflicting history remains rejected. Completed saved cycles are reused without rewriting them, and no history migration or learner reset is required.

Instructional-cycle assessments save one history row per changed KC coverage or misconception-support value. Unchanged scores carry forward when history is replayed; an absent score has the existing zero baseline. Returning an active misconception to zero is a change and is saved. A separate assessment marker retains the learner response and turn/controller facts. The score changes and marker commit together in one Mongo transaction, so an assessment cannot be partially accepted. Stable transition identities make identical retries idempotent and conflicting retries fail explicitly.

Loading reconstructs the current score state alongside conversation, selections, controller state, and model state. Existing bundled assessment histories remain readable without rewriting them. If a later model update or generation step is interrupted, resume reuses the accepted assessment without another scoring call or duplicate model gains. The existing per-record limits remain: 16 KiB per component extension and 32 KiB wire payload. Assessment batches are bounded at 256 rows and 1 MiB and require the configured Mongo replica set; no sequential-write substitute is used. Technical ownership is documented in the main repository's `docs/sparc-instructional-cycle.md`.

Saved-conversation restoration uses the retained-history snapshot to hold the initial
conversation hidden and inert until content checks and image decoding settle. It then
reveals the same mounted nodes after layout; the existing loading status is shown while
preparing them. Failures remain inline and failed figures still block their questions.
New tutor output retains progressive rendering. This also covers a saved first question
with no learner answer and requires no stored-data changes.

An explicitly authorized correction of an unanswered saved question appends a new
canonical state transition with the same question node ID. The original question and
its library version remain in the journal; the corrected version becomes active on
display, answer binding, and dialogue-context replay. This does not rescore prior work.

After generation failure, reload continues an unfinished accepted instructional event
under its original attempt and event identities. Assessment, feedback, and already saved
components are reused. Completed events restore without further generation. Text-size thresholds are advisory. Oversized generated prose is retained and reported in the [Recoverable Warning Log](Admin-Reference#recoverable-system-warnings).

### Dashboard counts and initialization

Practice history saves do not rebuild dashboard or course summaries. Dashboard
entry refreshes its history cache before reading dashboard or course snapshots;
last-used unit and resume state still save during practice. Dashboard cache
version 8 counts one assessed SPARC response, excluding intermediate checkpoints
and per-KC evidence copies. Older cache totals rebuild on dashboard access.

Failed browser retrieval attempts stop their subscription and observer, clear
partial vectors, and leave the category cache. A failed categorized-dialogue
initialization exposes the existing localized Try again action. Each explicit
attempt reinitializes the failed work; there is no automatic retry loop or
substitution for invalid data. The learner cannot submit before initialization
succeeds.

## Composing and saving instruction

Explanation and requested support are composed together in one structured AI
response. Written support is finished in that response; visual support supplies
the matching brief and description for the existing combined image/video search
or image generation. The practice question remains a separate call using the
completed explanation and actual support.

The existing library stores an `instruction` entry as one matched unit: `text`
is its explanation and optional `support` contains the companion text, heading,
and media reference. Browser indexes retain component-type and question-format boundaries and
use 0.95 for instruction and question reuse. Feedback uses 0.975; visual retrieval
remains one local maximum at 0.95. Browser search and server acceptance use the
same category-specific threshold. A saved instruction retains its original pairing on replay.

The canonical event journals `instruction:composed` before media resolution,
`instruction:resolved` after a requested visual succeeds, and
`instruction:accepted` after library acceptance. The composed checkpoint holds
the brief; resolved checkpoints hold the media; the accepted checkpoint appends
both display nodes together and immediately refreshes the visible instruction,
while the question is still generating and response controls remain disabled.
Written instructions advance directly from composed
to accepted. Each save is awaited before the next operation. The learner can respond once the question is saved and the instructional cycle is complete.

Retries and reloads use the last durable checkpoint, preserving the explanation
and its brief instead of regenerating completed work. Lost publication
acknowledgements use the existing accepted library decision. Old incomplete
unpaired moves are not resumed as matched instructions. Historical completed
nodes remain readable. Navigation guards discard late UI updates from another
scope. Loading messages are Preparing instruction, optional Preparing visual
support, and Preparing question; display order remains explanation, support,
question.

The learner’s profile and the teacher persona guide examples and wording. The assessor and move-selection rules receive neither persona. See [Learning profile](Profile-and-Account-Menu#learning-profile) and [Teacher persona](Content-Creation-Reference-Tables#teacher-persona).

## Finding reusable instruction

A learner can receive the same saved explanation, support, image, question, or feedback
in a new turn. Prior presentations remain in history and do not narrow the search.
The browser receives catalog IDs and compatible vectors after lesson authorization.
Transactions record each new decision and presentation under its own event. A retry
restores the accepted decision and preserves the identity and content of saved output.

Library context retains requested reading level, language, support kind, components,
and persona descriptions for inspection. These are generation context, not measurements
of the output. Image entries retain requestedLanguage; video.language remains the
cataloged language. Persona descriptions also enter the canonical instructional-need
embedding input for text and visuals. Optional personas extend the existing
representation without changing historical serialized inputs: old vectors remain
compatible and old records acquire no invented persona attributes. The existing
explicit reindex workflow accepts the extended representation. No live library rewrite
or automatic reindex is needed solely to add this optional context.

Reading level, language, support/composition labels, and personas never partition
browser indexes, filter database candidates, rerank results, or independently reject
the selected result. Keep the approved component-type and question-response-format
boundaries, compatible vectors, lesson authorization, and asset availability.
For a new instruction the browser ranks matching candidates by cosine similarity, with a
minimum of 0.95 (0.975 for feedback). The server checks the actual content and required
medium in score order. A removed, incomplete, or incompatible candidate gives the next
qualifying candidate a chance. Generation starts after all qualifying candidates are
exhausted. A service failure interrupts the turn. Saved turns restore their accepted content.

### Search and publication

Practice search and vector caches are browser-owned. A live vector publication
authorized for the caller's lesson access initializes each category index when an
actual component request first needs it, transferring IDs and vectors only. The
component type and question format determine the index;
startup does not preload unrelated categories. Later requests reuse the cache.
Database selectors define category membership;
the local search ranks qualifying instructions by similarity and breaks ties by entry ID.
The server checks each candidate until it accepts one or the search is exhausted. Feedback reuse uses
0.975; other text uses 0.95. Images and videos compete in one search at **0.95**.
Authored language is descriptive context, not a video eligibility filter; missing
authored language does not exclude videos. Interface locale remains separate.
Changes and removals update the local index; account changes clear cached vectors.

Query embeddings are cached locally after completion. The server proxies only
secret-bearing provider operations and handles content/decision/history persistence
and exact-ID content reads. Independent misses independently generate copies:
practice uses no generation locks, 500 ms polling, cross-call promises, video-first
search or second image search. Existing saved decisions still restore the content
already presented to that learner. Administrative curation and browsing locks are
separate maintenance operations. No TDF or learner-history migration is needed.

A local cache miss returns its query and vector directly to generation without a
server lookup or pending-request write. Publication validates this request under
the authenticated account and saves its accepted decision. A hit still fetches
and accepts the exact selected ID. Publication returns the already-held content
when its decision wins; a concurrently accepted decision remains authoritative.
Persisted history restores presented components. If publication succeeded but
history did not, a repeated generation may produce a draft; publication returns
the existing accepted content before that content is journaled.

Canonical history records each presentation. Assessment batches retain atomic, idempotent persistence.
Component persistence is still awaited and failures propagate. Excluding provider
calls, a new generated component now uses publication plus history persistence
(two calls rather than lookup, publication, history, presentation); a retrieved
component uses selected-ID lookup plus history persistence (two rather than three).

Visual primitives skip both primitive search and query embedding before their
brief is generated. The later combined image/video search remains the only visual
search. When storing the visual component, the server reuses the selected media's
existing vector for catalog browsing; it never stores an empty placeholder vector.
Authored assessment target vectors, when more than four misconceptions require
selection, are prepared alongside library caches during initialization. Scoring
uses the same completed-vector cache. Component generation order, provider retry
policy, and cache retention policy are unchanged.

A previously displayed question remains eligible for reuse on a later turn. Feedback search includes the answered question and learner answer. See [Shared instructional content library](Admin-Reference#shared-instructional-content-library) for inspection and curation.

## Images and video passages

New SPARC images are requested by GPT-6.1 Sol (`openai/gpt-6.1-sol`) through
OpenRouter's Responses API and its `openrouter:image_generation` tool. The tool
uses GPT Image 2.5 Sunburst (`openai/gpt-image-2.5-sunburst`) at Medium quality
with PNG output. The controller request is pinned to OpenAI with provider
fallback disabled, response storage disabled, and one tool call. The image
boundary requires exactly one completed raster result and fails rather than
substituting another model or text. Asset metadata records the image model and
quality; the dialogue model remains account-configured.

The existing model-specific retrieval selector restricts new image searches to
Sunburst entries. Previously saved images and learner decisions remain
readable without migration, deletion, or regeneration.

Images and video passages compete in one search at 0.95. The actual resource grounds the question. Generation follows a successful search with no eligible match. Service failures interrupt the turn.

The actual returned resource grounds the explanation and question. A video transcript
cannot establish unseen visual details. New visual requests follow this ordering even
when cached rich primitives exist. Accepted learner decisions resume their original
resource; an interrupted image generation retains its saved brief. The lesson-authorized
visual resolver shares the authenticated OpenRouter rate limit. No live video search,
transcript segmentation, visual inspection, or frame-analysis pipeline runs in instruction.
Private incomplete supported prompts retain their image-only behavior.

The player presents the stored interval in a themed frame with native captions and
controls. History retains the selected clip and question; administrative deletion
prevents reuse and displays **Administrative removal** on reload without rewriting learner records. A playback failure is
reported inline and does not silently replace the clip or advance the lesson.

See [Preparing a video catalog](Admin-Reference#preparing-a-video-catalog) for the administrator workflow.

## Lesson access

Execution uses server-verified lesson access for both dynamic-instruction policies. The existing enrollment, released-assignment and experiment-membership resolver owns access. Course execution uses the learner’s durable assignment context. Authentication alone, a client policy label or a retained history row does not grant execution access. Administrators retain author testing; participants are never promoted to administrators.

Runtime provider calls, own-history writes, shared retrieval/components and private/canonical media reads enforce that boundary. Editing, library inspection/curation/deletion, server credentials, unrelated private assets and other learners’ records retain their administrative or ownership restrictions. Fresh sessions resolve lesson credentials on the server without requiring an earlier history row; raw credential-returning permissions are not broadened.

Automatic demos and directly provisioned participants in server-marked demo lessons share 24-hour expiry and the existing 60 AI calls/hour per account and IP limit. Ordinary enrolled learners are not classified as demo accounts. Runtime failures dismiss the loading overlay and display an accessible retry message.
