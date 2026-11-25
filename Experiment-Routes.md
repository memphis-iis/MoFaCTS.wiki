# Experiment Routes

Use the experiment entry URL for a study and the course link for a class. The selected route determines the sign-in flow, which lesson the participant can access, and how a return visit resumes.

## Route Behavior Model

1. Upload the study lesson or condition family and set its `experimentTarget`. Share `/experiment/<target>` on the intended site. Participants can open the URL directly.
2. The route loads the entry settings and opens participant sign-in. Follow the lesson's password requirement for manual entry. Automatic provider entry has its own [Prolific prerequisites](#prolific-entry-and-return-visits).
3. Launch resolves the authorized experiment lesson. A condition family selects and saves a child TDF so return visits can reuse it. The optional `/<xcond>` segment is an input to [delivery-settings selection](Content-Creation-Reference-Tables#deliverysettings). [Condition load balancing](Content-Creation-Reference-Tables#condition-load-balancing) governs which child TDF is assigned.
4. Check initial entry, return entry and completion on the intended installation before sharing links. Use the [course access workflow](Enrolled-Students#access-your-class) for class assignments.

## Manual participant entry

The **Experiment Portal** prompts for a **Participation ID** unless the root lesson supplies `tutor.deliverySettings.experimentLoginText`. Share the exact study link and tell participants which identifier to enter on initial and return visits.

- **Passwordless.** Use 3 to 32 characters from `A–Z`, `0–9`, `.`, `_`, and `-`. MoFaCTS ignores letter case in these IDs. The first successful entry creates an account bound to the study. Returning with the same ID and target resumes that account. IDs already in use by other accounts or studies are rejected. Use a distinct ID for each participant, including across manual passwordless studies. A completed standalone lesson can display **This participation ID has already completed this experiment** when the participant returns.
- **Password required.** If the root sets `experimentPasswordRequired` to `true`, the portal asks for a password. An ordinary MoFaCTS password account enters with its existing credentials. A pre-existing study-only password account must be bound to that target. The passwordless form does not create or admit accounts for a password-protected study.

Use the [researcher study checklist](Researcher-Guide#design-a-study) to verify participant access and return behavior before distributing the link.

## Ordinary Sign-In and Experiment Continuation

An explicit ordinary destination such as `/home` or `/auth/login` opens ordinary sign-in when authentication is required. Remembered experiment cookies cannot override that destination. Ordinary sign-in clears the experiment target, condition, experiment-only login presentation, embedded-key mode, and public-demo routing metadata; learner histories and saved progress remain intact.

The experiment-routing cookies are shared across tabs. Clearing them on ordinary sign-in also clears remembered routing for other tabs. Opening an explicit `/experiment/:target/:xcond?` URL establishes the requested experiment context again. Existing authenticated experiment flows retain their in-tab context.

Shared `/content/:tdfId` and `/instructions/:tdfId` routes continue an active or remembered experiment. A known ordinary password or provider login takes precedence over old cookies on those lesson routes. Authentication remains per tab, so a new tab can need login even when another tab is signed in. Public demos remain experiments, with their existing launch, exit, and expiry behavior.

## Waiting periods and return visits

A waiting period holds the participant on the instructions screen before the affected unit. Set its duration in [delivery settings](Content-Creation-Reference-Tables#timing-scheduling-and-answer-controls). The study uses the participant's saved condition and current unit to determine the duration. When a return visit opens the same unfinished wait, it uses the saved start and duration. The instructions show the remaining time and enable **Continue** when the wait ends.

Test the initial visit and a return with the same study identity before recruitment. Verify that the expected unit opens after the wait. If you configure timed instructions on that unit as well, the waiting period takes precedence. [Instruction display timing](Content-Creation-Reference-Tables#unit)

## Participant Lesson Layout

Experiment participants enter the lesson without the ordinary Practice header and sidebar. After instructions, the lesson fills the available viewport, including its question controls and video surfaces.

For implementation details, see [Lesson launch preparation](Developer-Reference-Guide#lesson-launch-preparation).

## Prolific entry and return visits

A Prolific launch uses `/experiment/<study-id>` and includes `PROLIFIC_PID`, `STUDY_ID`, and `SESSION_ID` exactly once. The study ID must match the experiment target. The experiment needs passwordless entry, a valid root completion URL, and a linked Prolific study for the same root and owner. [Exact study URL and package settings](Content-Creation-Reference-Tables#prolific-participation) · [Linking a study](Researcher-Guide#existing-study-management)

Reusing the same identity triple resumes the saved account, condition, and progress. A new study uses a separate participation account. A different submission ID for the same participant and study causes an identity error. Check the Prolific study when reconciling eligibility and submission ownership. After automatic sign-in, MoFaCTS removes those values from the displayed URL. Use the original study link when testing or sharing entry. Launches with no Prolific parameters use ordinary participant sign-in. Invalid automatic launches show an error.

Use the private return link sent in the reminder for that participant. A valid study binding and unfinished participation are still required. The link opens the current saved state and may show the countdown before a lockout ends. A cancelled reminder or completed participation prevents return through that link. After the first session is saved, reopening the original study link can return the participant to Prolific's completion page. The researcher panel explains [first-session and study completion](Researcher-Guide#existing-study-management).

<a id="unsupported-class-sign-in-urls"></a>

## Class invitation links

The current `/classes/<teacher-id>/<section-id>` link opens ordinary sign-in when needed, then requests section enrollment. The server checks that the teacher owns the section's course. An old instructor-only `/classes/<teacher>` URL has no section to enroll in. Use the link copied from [Course Management](Class-Setup-and-Assignment-Workflow#invite-learners) and follow the [learner enrollment steps](Enrolled-Students#access-your-class).

## Operator Checks for Route-Related Failures

1. Confirm the site's URL and whether the learner needs a study link or a course assignment.
2. For a study, check the target, sign-in mode, selected condition family, and any saved waiting period. For Prolific, compare the linked study, root, and completion URL.
3. For a course, check the learner's account, section membership, assignment, and availability. [Assignment troubleshooting](Enrolled-Students#if-a-class-or-assignment-is-missing)
4. If the lesson opened in the wrong context, reopen the exact study link or the ordinary home destination. Use the same account to retain saved progress.

## Route-Related Symptoms

- Student signs in but does not reach expected lesson.
- Student lands on home page instead of assigned experiment.
- Launch starts but immediately redirects out of experiment.

Use [Troubleshooting](Troubleshooting) for symptom-level triage and [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow) for assignment verification.

## See Also

- [Researcher Guide](Researcher-Guide)
- [Developer Reference Guide](Developer-Reference-Guide)
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow)
- [Settings.json Reference](Settings-json-Reference)
- [Troubleshooting](Troubleshooting)
