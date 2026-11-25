# AutoTutor Sessions

AutoTutor dialogue in MoFaCTS uses SPARC documents and runtime-owned instructional productions. Authors define the intended knowledge and misconceptions, choose an instructional policy, and configure access to an OpenRouter model. The general [SPARC project concepts](SPARC) apply beyond this dialogue mode.

## Prepare a dialogue lesson

Start with the shared [lesson creation workflow](Quick-Start-Content-Creation#create-and-test-a-lesson), then configure a `sparcsession` unit to select its authored SPARC page. The document uses the `sparc` engine and the `sparc-autotutor-v1` instructional adapter. [SPARC pages in a stimulus file](Stimulus-files-(content)#sparc-pages) explains the package structure; [TutorScript instructional control](Introduction-to-TutorScript#autotutor-instructional-control) defines the adapter and policies.

Choose the controller to suit the study or lesson. Categorized instruction supports automatic move selection and student selection. Progressive scaffolding supplies a separate supported policy. Define the expectation and misconception rubric before generating instruction, and test both successful answers and plausible errors with the resulting lesson.

## Categorized dialogue targets

Each entry in `autoTutorTargets.expectations` and `autoTutorTargets.misconceptions` requires a `category`: `fact`, `model`, `rule`, `fact-model`, `fact-rule`, `model-rule`, or `fact-model-rule`. Upload validation identifies a missing or invalid category on the affected target.

For an expectation, classify what the learner should know. For a misconception, classify the knowledge that corrects it. Use the conceptual definitions and examples in [Knowledge component categories](SPARC#knowledge-component-categories); the tutor retains that authored category throughout instruction.

The [SPARC instructional cycle](SPARC-Instructional-Cycle-Specification) explains target progression, the assistance values of different moves, assessment evidence, and reusable instruction. Use it to understand the experimental contrast between automatic and student choice. The learner's actual menu and response controls are documented in [Learning with a SPARC tutor](Student-Overview#learning-with-a-sparc-tutor).

## Orient learners and test the lesson

Set `unit.sparcsession.orientationMode` to control KC/progress headings and transition bridges: `full` is the default, with `headings` and `off` available. Use the [orientation field reference](Content-Creation-Reference-Tables#sparc-turn-orientation) for the configuration example and saved-turn behavior.

Check that the selected page loads, the intended controller is active, targets and categories are correct, responses save, and the lesson can resume after interruption. Review model credentials and the study's consent and data-handling requirements before use with participants. [Researcher Guide](Researcher-Guide#consent-and-privacy)

## Unsupported standalone packages

The standalone `autotutorsession` selector is unsupported. Upload and launch reject it; the application does not translate it into a SPARC lesson. Reauthor the lesson using the supported document and adapter contracts.

Retained AutoTutor records remain available to historical analytics and exports. This compatibility does not convert an old lesson or migrate its content. Existing SPARC histories, model state, assignments, and accepted instructional decisions remain attached to their own lesson identities.
