# Glossary

This page is the canonical source for wiki terminology.

## Core Content Terms

| Term | Canonical Definition |
|---|---|
| Lesson | The content a learner opens from the dashboard or a launch link. A package can contain more than one lesson or provide the conditions for a single study. [Package identity](Quick-Start-Content-Creation#package-identity-copies-and-updates) |
| TutorScript | JSON language for instructional documents and productions. [TutorScript language reference](TutorScript-Syntax-Reference#language-reference) |
| SPARC document | Declarative instructional page with stable nodes, learner-action mappings, working-memory facts, and executable rules. [Documents and identity](TutorScript-Syntax-Reference#documents-and-identity) |
| Production rule | A teaching directive with fact conditions, optional tests, and effects. [Learner actions and production rules](TutorScript-Syntax-Reference#learner-actions-and-production-rules) |
| Knowledge component (KC) | A piece of knowledge or skill that a learner can acquire and use. An authored identity groups evidence for that knowledge. [SPARC concepts](SPARC#knowledge-evidence-and-instruction) |
| TDF | Tutor Definition File. JSON configuration that defines lesson structure and behavior (`tutor.setspec`, `tutor.unit`, `deliverySettings`, session objects, etc.). |
| TDF package | The ZIP upload bundle containing at minimum a TDF and its referenced stimulus file, plus optional assets. |
| Root TDF | The primary TDF entry for a lesson that can include randomized condition variants (sub-TDFs). |
| Sub-TDF | A condition variant under a root TDF, typically tracked for assignment/counts rather than shown as a separate lesson. |

## Stimulus Terms

| Term | Canonical Definition |
|---|---|
| Stimulus file | JSON content file referenced by `setspec.stimulusfile`; stores the instructional items/questions and answer data. |
| Canonical media reference | A lesson-scoped reference to an uploaded asset. It must resolve within the owning lesson and stimulus set. |
| Cluster | A group of one or more related stimuli (`stims`) in the stimulus file. Many scheduling rules select at the cluster level (for example `clusterlist`). |
| Stim / stims | A single stimulus entry (`stim`) or the array of stimulus entries (`stims`) inside a cluster. A stim contains fields like `display` and `response`. |
| Schedule | The generated per-student sequence of assessment trials produced from an `assessmentsession` template. |
| Group template | In assessment sessions, the `conditiontemplatesbygroup` pattern that defines how clusters repeat and are positioned. |
| AutoTutor dialogue | Conversational instruction delivered through a SPARC lesson policy. [AutoTutor sessions](AutoTutor-Sessions) |
| H5P historical records | Retained exports from an earlier trial display. [Interpreting retained H5P data](Data-Output#interpreting-retained-h5p-data) |
| Condition-root export | A report/export scope that can include multiple related condition branches for a root lesson target. |
| Unit template | A reusable unit definition stored in `setspec.unitTemplate`, commonly used by adaptive video logic. |

## Settings Scope Terms

| Term | Canonical Definition |
|---|---|
| `deliverySettings` | Settings for timing, sequencing, feedback, answer controls, and presentation. [Field scopes and defaults](Content-Creation-Reference-Tables#deliverysettings) |
| Legacy delivery setting names | Older content and historical docs may use `deliveryparams` and `uiSettings`. New authoring should use `deliverySettings`. |

## Audio/API Flow Terms

| Term | Canonical Definition |
|---|---|
| Embedded API keys | Provider credentials supplied in TDF `setspec`, such as `speechAPIKey` and `textToSpeechAPIKey`. [Audio key resolution](Audio-and-Speech-Settings#api-key-usage) explains authorized use. |
| Account menu | The top-right authenticated user menu that shows avatar, display name, role, and user actions such as Profile, Audio settings, theme selection, and Log out. |
| Profile | User settings page reached from the Account menu; stores private account name, public display name/avatar, and personal OpenRouter settings. |
| Profile flow | Ordinary signed-in learning using the person's account and saved preferences. Audio credentials follow the shared [key-resolution rules](Audio-and-Speech-Settings#api-key-usage). |
| OpenRouter profile settings | Personal provider configuration managed from [Profile](Profile-and-Account-Menu#openrouter). The saved key is encrypted on the server; Profile reads configured status rather than the key value. |
| Experiment logins | Study-specific entry routes that establish participant and lesson context. See [Experiment Routes](Experiment-Routes); audio access follows the authorized lesson context. |

## Related Pages

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Content Creation Reference Tables](Content-Creation-Reference-Tables)
- [Stimulus Files (Content)](Stimulus-files-(content))
- [Audio & Speech Settings](Audio-and-Speech-Settings)
- [Profile and Account Menu](Profile-and-Account-Menu)
- [Student Overview](Student-Overview)
