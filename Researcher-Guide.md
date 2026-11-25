# Researcher Guide

Use MoFaCTS to author instructional content, configure a study, and interpret learner data. Content creation is shared by researchers, teachers, and students making their own material. Study-specific recruitment, consent, and analysis guidance follows it here.

<a id="start-here"></a>

## Create instructional content

Start by building a small lesson, uploading it, and testing the learner experience. This procedure applies to lessons for personal practice, classes, and studies. [Create and test a lesson](Quick-Start-Content-Creation#create-and-test-a-lesson)

- [TDF fields and settings](Content-Creation-Reference-Tables)
- [Stimulus files and prompt examples](Stimulus-files-(content))
- [Trial types](Trial-Types-Reference)
- [Anki import](Anki-Import-Guide)
- [Audio and speech](Audio-and-Speech-Settings)
- [TutorScript authoring](Introduction-to-TutorScript)

<a id="researcher-map"></a>

## Design a study

- Trace assignment, sign-in, and launch context. [Experiment routes](Experiment-Routes)
- Choose a learning or assessment schedule. [Learning sessions](learningsession-(learning-units)) · [Assessment sessions](assessmentsession-(assessment-units))
- Configure video checkpoints or dialogue. [Video units and adaptive logic](videosession-(video-units-and-adaptive-logic)) · [AutoTutor sessions](AutoTutor-Sessions)
- Interpret adaptive practice and SPARC instructional decisions. [Learning algorithms](Learning-Algorithms-Reference) · [SPARC](SPARC)
- Inspect demonstration and experimental features. [Public demonstrations](Public-Demos) · [PhET simulation pilot](PhET-Simulation-Pilot) · [Gaze tracking prototype](Gaze-Tracking-Prototype) · [Skeleton demo](Skeleton-Demo)

<a id="prolific-studies"></a>

## Prolific researcher panel

### Test setup

Use **Add test participant** to create a Prolific test account with an unused email address. The tester sets a password through Prolific's password-reset flow. Prolific must enable testing for the workspace; MoFaCTS cannot enable it. Test account receipts do not create learner answers or participation records.

Select an existing Prolific draft and a separately uploaded unused MoFaCTS experiment, then choose **Prepare test-study setup**. Review the workspace, experiment, launch URL and completion code; select the code if several are available. **Create test study from draft** configures the external URL, creates the Prolific test study and binds its returned identity and completion URL automatically. An unconfigured experiment can be selected without first editing its TDF. Existing study use, history, progress or assignments prevent automatic configuration.

**Test setup history** shows ready links and incomplete operations. Continue a known created study to finish its local setup without creating another study. An uncertain creation is never automatically repeated; investigate on Prolific. Definitive failures can be retried explicitly; a fresh review can replace an unsent or definitively failed setup. Uncertain reservations remain in place. This is separate from real recruitment and does not automatically approve, pay bonuses or message participants. Before recruitment, test the full launch-to-completion workflow on the intended deployment, including expansion of Prolific's study placeholders.

### Existing study management

Administrators open **Prolific** under **Admin** in the sidebar or compact menu. Teachers can open `/prolific` directly. Each researcher connects their own API token, selects a workspace/project and existing study, and links it to their own MoFaCTS experiment with reminder text. Tokens are encrypted server-side using the deployment's existing encryption key and are never published. The study ID and root `prolificCompletionUrl` must already be configured in the experiment. Linked identities cannot be reassigned to another account or lesson.

The panel provides study/participant progress, individual or selected-group approvals, manually entered bonuses with currency and fee/tax previews, individual or selected-group messages, and lockout-expiry reminders. Live-study creation/publishing, rejection, local participant removal, and longitudinal wave management stay outside MoFaCTS. Prolific participation records are separate from retained records of other recruitment systems.

The initial Prolific submission is completed after the first saved session, not after all return visits. A session ends at a positive lockout after completed work, or at the end of the entire assigned lesson. An initial lockout before any work does not count; saved adaptive units and the participant's selected condition determine completion. MoFaCTS saves local completion before requesting the redirect. Prolific owns completion-code actions, approval, and payment. Later visits use the private return links included in Prolific reminder messages and researcher-entered bonuses. Return links do not bypass lockouts. Ordinary experiment participants retain their existing entry and navigation.

Confirm each approval, message batch, or bonus preview explicitly. Bonus `accepted` means Prolific accepted the request, not that payment settled. Prolific's bonus payment endpoint is not idempotent; MoFaCTS durably claims each operation before sending and never repeats a claimed request. `review-required` indicates an uncertain result and blocks conflicting operations. Verify the result on Prolific and record an external review before deciding whether to prepare another operation. A recorded review is the researcher's assertion, not a provider receipt. Submitted operations retain their per-recipient outcomes for partial batches.

Reminders are queued once per saved lockout and processed in batches of up to 20 each minute. Completed/superseded sessions cancel pending reminders. Only definitively failed reminders offer an explicit retry. An uncertain send stays visible for review and is never automatically resent. Prolific controls email notifications for its messages. The experiment's configured lockout and Continue controls also govern returning participants.

Study and participant views show 20 rows per page. The panel shows the most recent 50 operations/reminders and 100 returned messages for the selected study, including explicitly labeled messages with no study specified; use Prolific for its full history. Routine history downloads identify Prolific participants by the opaque participation key in Anon Student Id. Operational participant, study, and submission IDs stay in the restricted researcher workflow. Do not share participant return links or export data publicly.

Use the [experiment fields](Content-Creation-Reference-Tables#prolific-participation) when configuring a package. Deployment maintainers can inspect the application repository's [Prolific integration contract](https://github.com/memphis-iis/mofacts/blob/main/docs/authoring.md#prolific-participation-and-researcher-controls); external provider behavior is defined in the [Prolific API documentation](https://docs.prolific.com/api-reference).

### Compatibility with older experiment packages

Mechanical Turk operations and their management page have been removed. MoFaCTS no longer creates Turk credential profiles, sends Turk messages, schedules reminders, or issues bonuses. Existing stored profiles and message records are not migrated or deleted. The old `mturkSandbox` setting is unused.

Old `turkemail`, `turkemailsubject`, and `turkbonus` unit and unit-template fields are accepted silently with any JSON value, hidden from authoring controls, and preserved during saves. They have no effect. Ordinary experiment login, lockout timing, Continue navigation, and existing Prolific entry remain available. The default login label is the localized Participant ID text; authored overrides still apply.


## Data Export

Download and interpret per-trial records. Record both the collection and export revisions when analyzing timing. [Data Output and Reports](Data-Output)

## Consent and Privacy

MoFaCTS is an application platform. Institution-specific consent language, IRB protocol, and legal review remain local responsibilities.

### What MoFaCTS provides

| Concern | MoFaCTS touchpoint | Documentation |
|---------|-------------------|---------------|
| What data is collected | Per-trial logs, responses, timing, correctness, scheduling state | [Data Output](Data-Output) |
| Where data is stored | MongoDB in the deployment environment | [Remote Install](Remote-Install) |
| Access controls | Login authentication and role-based access | [Settings-json Reference](Settings-json-Reference) |
| Retention/backup operations | Admin-managed environment practices | [Admin Reference](Admin-Reference) |

### What you must handle locally

- IRB application and approval
- informed consent language and procedures
- data sharing agreements
- participant de-identification beyond what the system itself provides

## Citation and Attribution

Use all of the following in serious research documentation:

1. record the exact version or commit hash used in the study
2. cite the relevant learning-model literature from [Learning Algorithms Reference](Learning-Algorithms-Reference#references)
3. record the deployment date and settings context
4. use [`CITATION.cff`](https://github.com/memphis-iis/mofacts/blob/main/CITATION.cff) when you need machine-readable software citation data

## Related guidance

For deployment responsibilities, consult [Settings.json Reference](Settings-json-Reference) and [Data Privacy, IRB and FERPA Notes](Data-Privacy-IRB-FERPA-Notes). The authoring and study-design links above provide the shared instructions for lesson formats and participant entry.
