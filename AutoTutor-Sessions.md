# AutoTutor Sessions

AutoTutor dialogue in MoFaCTS uses SPARC documents and runtime-owned instructional productions. Authors define the intended knowledge and misconceptions, choose an instructional policy, and configure access to an OpenRouter model. The general [SPARC project concepts](SPARC) apply beyond this dialogue mode.

## Prepare a dialogue lesson

Start with the shared [lesson creation workflow](Quick-Start-Content-Creation#create-and-test-a-lesson). Set `sparcsession.pageId` on the TDF unit to select the page in the stimulus file. Set the selected page's `display.schema` to `tutorscript-sparc/2.0` and its `display.unitType` to `sparc-autotutor-dialogue`. Include the dialogue nodes and choose a controller. [Complete TDF and stimulus examples](Introduction-to-TutorScript#how-the-tdf-and-stimulus-file-fit-together) · [SPARC page placement](Stimulus-files-(content)#sparc-pages)

## Controller and policy

The display's `instructionalController` requires `adapterId: "sparc-autotutor-v1"`, numeric `policyVersion: 1`, and one of these `policyId` values.

- `dynamic-instruction-agent-v2` lets the tutor sample an eligible categorized move.
- `dynamic-instruction-student-v2` lets the learner choose a categorized move from a menu.
- `progressive-scaffolding-v1` uses deterministic Pump, Prompt, Hint, and Assertion decisions based on the target and progress.

Both categorized policies need exactly one `dialogue.source` fact in `display.workingMemoryFacts` with a nonblank `slots.topic`. Progressive scaffolding needs a dialogue node with ID `opening-tutor-message` and a nonblank `value` containing the opening problem.

Omit `display.productionRules`. The controller builds the productions at runtime. The authored policy applies to authorized learners regardless of role. [Lesson access](SPARC-Instructional-Cycle-Specification#lesson-access)

### Dialogue targets

1. Define the stimulus clusters representing the knowledge to track. In `display.clusterTargets`, map each target to its zero-based `clusterIndex` and matching `clusterKC`. A declared cluster identity must match the identity on its stimulus cluster.
2. Add at least one entry to `display.autoTutorTargets.expectations`. Each entry needs a `clusterKC` from those mappings and nonblank `text` specifying what the learner should demonstrate.
3. In `display.autoTutorTargets.misconceptions`, give each incorrect idea a stable `id` and nonblank `text`. Use a specific plausible misconception so the assessment can distinguish evidence for it from an incomplete answer.

When the authored expectations cover more than one distinct `clusterKC`, upload needs an OpenRouter key available to the uploader to create the relationship graph. The embedding model is fixed for that operation. [Relationship graph and target progression](SPARC-Instructional-Cycle-Specification#target-progression)

## OpenRouter configuration

Lesson dialogue selects a key from the authorized TDF, the learner's saved Profile, then the administrator provider configuration. The model and reasoning choice come from the same source as the selected key. Supply a model there and choose a reasoning level supported by that model in the current catalog. An absent or invalid model produces a configuration error.

For a lesson-owned configuration, use `tutor.setspec.openRouterApiKey`, `openRouterModel`, and optional `openRouterReasoningLevel` (default `none`). Use [Profile](Profile-and-Account-Menu#openrouter) to set personal credentials or [Administrator API keys](Admin-Reference#administrator-api-keys) for the deployment configuration. The upload embedding operation uses the uploader's applicable key, independent of the dialogue model. The public demonstration and Admin Tests use the administrator provider configuration. [Public demonstrations](Public-Demos#content-ownership) · [SPARC live evaluation](Admin-Reference#sparc-live-evaluation)

Ordinary strict-schema dialogue requests let OpenRouter choose among compatible providers for the configured model. The separate [image generation path](SPARC-Instructional-Cycle-Specification#images-and-video-passages) pins its provider. Record the actual request configuration when provider choice matters to a study.

## Categorized dialogue targets

Each entry in `autoTutorTargets.expectations` and `autoTutorTargets.misconceptions` requires a `category` for a categorized policy. Choose an authored identifier from the [SPARC category table](SPARC#knowledge-component-categories). Upload validation identifies a missing or invalid category on the affected target.

The category is optional for progressive scaffolding. [Knowledge component categories](SPARC#knowledge-component-categories) explains how to classify expectations and misconceptions.

The [SPARC instructional cycle](SPARC-Instructional-Cycle-Specification) explains target progression, the assistance values of different moves, assessment evidence, and reusable instruction. Use it to understand the experimental contrast between automatic and student choice. The learner's actual menu and response controls are documented in [Learning with a SPARC tutor](Student-Overview#learning-with-a-sparc-tutor).

## Progressive scaffolding

The stimulus file supplies the opening problem. During the lesson, the selected move determines the language-model request. [AutoTutor runtime prompts](TutorScript-Syntax-Reference#autotutor-dialogue-prompts)

The deterministic policy commits a completed turn after successful evaluation and realization. Its graduation check uses `dialogue.graduation` in working memory. By default it requires every expectation to reach the coverage criterion, allows zero active misconceptions, and ends after at most 50 assessed turns. An authored `maxTurns` must be a positive integer. Interpret a turn-limit ending separately from completion by demonstrated coverage. Check saved work and end states with the policy you intend to use.

## Dialogue settings

### SPARC turn orientation

Set `sparcsession.orientationMode` in the lesson's TDF `tutor.unit` entry. Keep the other `sparcsession` fields.

```json
{
  "sparcsession": {
    "orientationMode": "headings"
  }
}
```

The setting applies to the categorized policies. Upload and editor validation accept three values, including in unit templates.

- `full` is the default. It shows knowledge-component and progress headings and adds short generated transitions when needed.
- `headings` shows those headings, including the final progress count. It skips bridge generation.
- `off` shows the turn number alone.

Changes apply to new turns. The application saves the accepted mode, progress, and presentation with each turn. Resume uses the mode and components already saved for an interrupted turn. Older interrupted events without a saved mode finish according to their existing orientation records, including when interrupted during submission, assessment, or feedback.

The heading uses the target's authored wording beside the localized turn number. Its remaining count is the number of distinct required KCs below the lesson criterion, including an unfinished current KC. Extra turns and misconception repairs leave the number of required goals unchanged. The display is a snapshot for that turn. The count describes progress against the lesson criterion.

In `full`, a short bridge appears at the first KC, changes of KC, misconception repair and return, completion, and when the learner demonstrates additional knowledge while working on the same KC. Staying on the same KC without new gains retains the heading and progress count alone. Switching before meeting a goal gives a neutral bridge. The bridge mentions how many goals remain at startup, when that count falls, and at completion.

The lesson shows previous-answer feedback before the new heading and bridge. Then it presents the selected explanation, support, and question, or just the question for a question-only move. With a student menu, the destination's bridge waits for the accepted choice and shares one turn heading with the menu. Both enabled modes show the final progress count within the last turn.

### Starting knowledge component

For a categorized policy, supply an expectation’s exact `clusterKC` in `unit.sparcsession.startingKC` to begin the generated chain there. With the field omitted, the categorized policy starts at the most central expectation. See [Target progression](SPARC-Instructional-Cycle-Specification#target-progression).

### Generated text reading level

Available settings for `unit.sparcsession.readingLevel` are `unbiased` (also the default when omitted), `junior-high-freshman` (grade 6), `high-school-freshman` (grade 9), or `college-freshman` (first year). The biased options add audience directions to learner-facing text production, including feedback, explanations, questions/choices, written support, and figure descriptions. They simplify vocabulary and sentence structure while preserving concepts, qualifications, reasoning, and assistance. Scoring and instructional control do not receive the directions; image generation, existing media, and authored content are unchanged. Prompt guidance does not guarantee a measured reading grade.

### Teacher persona

Set the teacher persona in the lesson TDF (existing lessons may omit it):

```json
{
  "sparcsession": {
    "teacherPersona": {
      "traits": ["Patient", "Concise"],
      "abilities": ["Explain introductory statistics"],
      "experiences": ["Instruction for students new to statistics"],
      "teachingStyle": ["Emphasize conceptual understanding and explain why procedures work"]
    }
  }
}
```

Each optional category accepts up to eight nonblank descriptions of up to 240 characters. Use single-line text. Teacher descriptions guide wording and examples within the selected instructional move. Learners can enter their own preferences under [Learning profile](Profile-and-Account-Menu#learning-profile).

## Test the lesson

Check that the selected page loads, the intended controller is active, targets and categories are correct, responses save, and the lesson can resume after interruption. Review model credentials and the study's consent and data-handling requirements before use with participants. [Researcher Guide](Researcher-Guide#consent-and-privacy)

## Unsupported standalone packages

The standalone `autotutorsession` selector is unsupported. Upload and launch reject it; the application does not translate it into a SPARC lesson. Reauthor the lesson using the supported document and adapter contracts.

Retained AutoTutor records remain available to historical analytics and exports. This compatibility does not convert an old lesson or migrate its content. Existing SPARC histories, model state, assignments, and accepted instructional decisions remain attached to their own lesson identities.
