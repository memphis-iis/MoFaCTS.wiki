# Site Administration

Use this guide to manage accounts, deployment settings, instructional assets, backups, and diagnostic tools. Start with [deployment](Remote-Install) and [runtime configuration](Settings-json-Reference) when establishing a site. For classroom and study work, use the [teacher workflow](Class-Setup-and-Assignment-Workflow) and [researcher guide](Researcher-Guide).

[Roles](#user-roles-and-permissions) · [Accounts](#user-admin) · [Logging](#admin-controls) · [Themes](#visual-themes) · [Branding](#deployment-branding) · [Library](#shared-instructional-content-library) · [Backups](#backup-archives) · [Diagnostic tools](#diagnostic-tools)


<a id="User-Roles"></a>

## User roles and permissions

### Overview

MoFaCTS uses Meteor's `alanning:roles` package for administrative and teaching privileges. Protected server methods and reads enforce their own authorization. [Roles package](https://github.com/alanning/meteor-roles/)

### Role Assignment

Use the deployment's [role settings](Settings-json-Reference#initroles-object) to grant startup and login roles. Change existing account roles in [User Admin](#user-admin).

### Available Roles

The account controls manage **admin** and **teacher** grants. Ordinary signed-in learners use their available lessons and personal progress tools.

- Administrators manage accounts, provider settings, branding and system controls.
- Teachers create classes, assign available lessons and use [Instructor Reporting](Class-Setup-and-Assignment-Workflow#instructor-reporting).
- Ordinary accounts can create or upload material through the [authoring workflow](Quick-Start-Content-Creation#create-and-test-a-lesson).

For access granted by a lesson owner, use [Share a lesson](Quick-Start-Content-Creation#share-a-lesson). For export authorization, use [Data Download](Data-Output#overview).

Users who try to open a role-restricted page without the required role see an access-denied page instead of the protected tool:

![Access denied page](images/screenshots/15-access-denied.png)


<a id="User-Admin"></a>

## User Admin

User Admin is an administrator-only page. It includes deployment provider settings, a paginated account list and batch account import.

- **User list** shows up to 50 accounts per page. Filter accounts and use the page controls. Loading and error states distinguish an unfinished request from an empty result.
- **Role controls** add or remove admin and teacher grants. Another administrator must remove your own admin role. If site settings grant the selected role, update those settings first, then remove the role here.
- **Delete** removes the account and its learner history, experiment progress, and enrollment mappings. The server blocks self-deletion and accounts with deployment-granted roles, owned lessons, uploaded assets, courses they teach, or authored custom themes. Resolve those dependencies first. Check the account identifier in the inline confirmation and follow the site's data-retention procedure for existing exports and backups.
- **Import user file** creates accounts from a comma-separated CSV. Put a header on the first row, email in column 1, and a password of at least eight characters in column 2. The importer skips existing ordinary accounts, preserving their credentials and enrollment. New accounts follow the site's verification settings and join courses separately. Keep the roster private since it contains passwords. Review the created, skipped, and failed rows. A row that fails after account creation can leave an account in place. Check that account before retrying or resending verification.
- **Compose News Email** opens your mail app with a BCC draft. The server uses the account's canonical email or first recorded address, then validates and deduplicates addresses. Review the recipient list and draft before sending.
- **Provider settings:** Set the deployment OpenRouter model/reasoning and provider keys through the controls described under [Administrator API keys](#administrator-api-keys).

Teachers use the [class and assignment tools](Class-Setup-and-Assignment-Workflow) for their teaching workflow.

### Administrator API keys

The administrator key controls report whether a stored OpenRouter, Google text-to-speech, or Google speech-recognition key can be decrypted for use. If decryption fails, the interface asks for a replacement. Enter the replacement through the existing provider key control. An encrypted value being present does not establish that the provider can be used; dashboard audio indicators also take key usability into account. This status does not independently verify provider acceptance or remaining credit.

<a id="Admin-Controls"></a>

## Admin Controls

The Admin Control Panel is available to users with the `admin` role. It provides server status information and persisted logging controls.

1. **Server Status** shows filesystem utilization for `/` as seen by the app process.
2. **Server Logging** controls MoFaCTS `serverConsole` output across server processes.
   - **Off**: Suppresses `serverConsole` output.
   - **Routine Server Logs**: Shows normal operational diagnostics. This is the default.
   - **Detailed Server Logs**: Includes routine diagnostics and level-2 trace messages.
3. **Browser Console Logging** controls MoFaCTS `clientConsole` output in authenticated browsers.
   - **Off** suppresses `clientConsole` output and is the default.
   - **Important Diagnostics**: Shows level-1 diagnostics.
   - **Detailed Trace**: Shows level-1 and level-2 diagnostics.

Logging selections are saved immediately. While a save is pending, that radio group is disabled and displays inline status. A successful save displays confirmation; a failed save restores the previous selection and displays the error.

## Visual themes

Open **Theme** as an administrator. The library identifies the current **Active Server Theme**. Select **Activate** on a row to change the site default. People with a [personal theme selection](Profile-and-Account-Menu#visual-preferences) can continue using their selected theme.

Use **Export Active Theme** to keep the current JSON before making changes. Editing a field saves when the changed field is committed. The color picker also saves after a short pause. Check inline errors and the confirmed value before moving on. Editing a built-in theme creates and activates a custom copy. **Duplicate** and **Import** also activate the new theme. The theme importer accepts JSON files up to 10 MiB.

Use **Rename** or **Delete** on custom themes. Deleting the active theme restores an available default. **Reset to Default Theme** activates the bundled Default and retains the custom library entries. To create a palette-based theme, open **Generate Theme**, choose a base and a palette, and preview it before creating and activating it. The preview applies deterministic color and contrast calculations. Check readability and keyboard focus in the real site after activating it.

Use [Custom Help Page Setup](Custom-Help-Page-Setup) for the help text associated with the active theme.

## Deployment branding

Use **Theme → Branding and Landing Page** to edit the deployment Brand Profile: product and organization identity, icons, public sections and demos, translated copy, and legal/support destinations. Visual themes control appearance independently. Save or import a draft, inspect the preview and incomplete-language list, then choose **Publish Brand Profile**. Publication requires all ten supported interface languages and the required identity, icon, layout and legal fields. Public surfaces read only the published profile. JSON import/export supports reuse across installations; importing does not publish.

## Shared instructional content library

At the top of **Content**, select **Inspect instructional content library** to browse the single shared repository at `/sparcImageLibrary`. It contains images, explanations, support, questions, and historical feedback from across lessons. New feedback and evaluation are answer-specific and never retrieved from or published to this library. These controls are administrator-only.

Deployment does not automatically move shared library content between servers. The separate [fresh-library seed tool and operator guide](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/instructional-library-transfer.md) prepare a checksummed content/media bundle and seed an empty destination library only when explicitly applied. Learner records and credentials are excluded.

The library opens in **Topics**, with a representative thumbnail, semantic label, component count, and subgroup count per topic. Click a topic to see its subgroups, then click a subgroup to see its component thumbnails. Use the breadcrumb links to return to the parent subgroup, topic, or Topics overview. Inside a subgroup, thumbnails sort by type—**Explanation, Feedback, Image, Question, Support, Video passage**—then from closest to that subgroup's center outward within each type. This ordering stays consistent across **Show more components** pages. The label below each thumbnail identifies its component type; it does not show the KLI category. Video passages show YouTube poster thumbnails; opening a passage uses its saved start/end interval.

Click a thumbnail to inspect it above the grid. Text inspection displays rendered Markdown and saved answer choices. **Revise** updates the current item in place. The library has no revision history or parent links. Question revisions include the question text, answer options, and correct-answer markers. **Delete** removes the component from future retrieval and keeps a removal receipt without archiving the deleted content. See [Saving answers and resuming a lesson](SPARC-Instructional-Cycle-Specification#saving-answers-and-resuming-a-lesson) for what learners see after a revision or deletion.

Image inspection shows the saved description, creation date, and generator model. Click the image to open a full-size view in a new tab, where browser zoom is available. Deleting an image or a video also removes dependent support. **Revise image** accepts PNG, JPEG, or WebP up to 8 MiB. Review the replacement and its plain-text description before **Save revision**. Use a replacement that preserves the instruction and question the image supports. [Full-size image access](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/theme-presentation.md#library-image-access)

The library uses the selected theme for fonts, sizing, card surfaces, and controls. Images and text can belong to the same group. Group counts adjust automatically as content changes. A topic with no further split has one subgroup. Use **Show more components** for the next page of up to 24 components.

The server keeps the index up to date in the background. Opening the library loads topic previews. Subgroup previews load when you open a topic. Browsing makes no model requests. While additions are being indexed you may see the previous results. Reopen **Topics** to refresh them. After a revision or deletion, the library waits for the updated groups. If indexing fails, the library reports the error and the server retries automatically. The first index and changes to representative examples trigger background labeling through OpenRouter using the deployment credentials and model in [User Admin](#administrator-api-keys). These groups only organize the administrator’s view. They do not affect which items a learner can receive.

See [Finding reusable instruction](SPARC-Instructional-Cycle-Specification#finding-reusable-instruction) for which library entries can be selected during a lesson and how a learner's prior presentations are retained.

### Preparing a video catalog

Configure the private [YouTube and Supadata settings](Settings-json-Reference#video-catalog-credentials) and the lesson's [OpenRouter configuration](AutoTutor-Sessions#openrouter-configuration). In **Content**, select an eligible SPARC package or condition with an authored AutoTutor page, then choose **Build video catalog**. Use **First KCs (blank = all)** to process the first 1–1,000 authored targets. Failed targets still count toward that selection. Run the builder explicitly before using the catalog.

Each expectation and misconception supplies its full text to one YouTube search for the top relevant, captioned, embeddable video. The query omits the package and condition names. Supadata requests existing captions in the authored language. Repeated videos share a saved transcript for that language. A missing match, unavailable captions, or a transcript without useful passages leaves the target incomplete. The builder evaluates one video per target. Use the error shown for that target and run **Build video catalog** again after resolving it. A still-pending transcript request can also resume on the next invocation using the saved job.

The configured dialogue model selects caption ranges for self-contained passages of at most 30 seconds. MoFaCTS calculates the timestamps and stores the passages and embeddings in the shared library with the originating package and KC. Completed preparations can be reused on subsequent builds. The origin records provenance. Future instructional selection uses the [shared search](SPARC-Instructional-Cycle-Specification#finding-reusable-instruction).

## Backup archives

### Create and verify an archive

Open **Admin → Backups** as an administrator. Check the local destination and component settings, then choose **Create Backup**. Review the **Manifest** for included files and warnings. The archive is a compressed copy of application data and can contain learner records, settings, credentials, and key files. Store approved copies in protected off-server storage. See [Backup settings](Settings-json-Reference#backup-settings) for the component defaults and paths.

**Verify** checks the archive, manifest, and entry checksums. A restore rehearsal is a separate check. Use **Download** on a complete or verified archive. The download link can be used once within five minutes and requires the issuing account to still be an administrator. Request a new download if it expires or fails, and keep the link private.

### Restore an archive

Plan a maintenance window and stop learner and content writes. Backups, verification, deletion, and restore exclude one another inside the app process. Ordinary writes have no equivalent maintenance gate. Select the intended complete or verified archive, choose **Restore**, and type `RESTORE`. The app creates a pre-restore archive when configured and verifies the source before replacing collections.

Restore replaces live application collections with archived contents and preserves the backup-job and audit-log collections. It validates saved history sequence positions before clearing collections, reconciles committed history counters, and clears derived dashboards for reconstruction. Learner history and personal lesson settings revert to the archive. With local storage, an included dynamic-asset directory is replaced in full. If the archive omitted that directory, existing files stay in place. Apply server settings, environment files, and key material separately when rebuilding the host.

The database and asset replacement can fail after earlier writes have changed. On failure, keep writers stopped and check the saved recovery point before retrying. After a successful restore, verify expected accounts, learner records, and content assets before reopening the site. Use the [host backup and restore workflow](Deployment-Guide#host-backup-and-recovery) when recovering a full installation or database roles.

### Remove an archive

Use **Delete** on a complete, verified, or failed job with an archive filename. Type `DELETE` and confirm the selected archive. The action removes that local file and retains the job and audit records. The page lists up to 50 recent backups. Use your retention procedure for old archives and off-server copies.

## Diagnostic tools

For a disposable lesson test, an administrator or teacher can press **Ctrl+Shift+S** on Windows or **Command+Shift+S** on macOS to end the current unit from instructions or the learner delivery surface. This invokes the unit transition, including progression state changes. Complete an ordinary learner run to validate timing, feedback, or completion rules.

### AI Content Prompt Lab

Open the **AI Content Prompt Lab** in Admin Tests to inspect the same pipeline used by the content creator. It uses the administrator's selected model and exposes stage instructions, reasoning, output budget, schema, request traces, source decisions, unresolved items, and review. Runs make real provider requests. Stage retry reuses validated upstream results and rebuilds downstream results; named checkpoints and drafts remain in the current browser. A trace or checkpoint does not publish a lesson. See [Quick Start: Content Creation](Quick-Start-Content-Creation#ai-assisted-creation) for the author-facing workflow.

The nine editable AI stages cover request interpretation, table generation/formatting, list-page selection, list-region selection, source-field selection, definition generation, direct-image evaluation, detail-link selection, and detail-image evaluation. The administrator model is shown read-only. Each stage exposes its instructions, effective reasoning, visible-output budget, and strict schema.

Inspect a stage's input, exact non-secret request, parsed response, validation, and provider-supplied usage or cost before retrying it. Source traces show candidate IDs and rationales, the direct/detail/pattern route, canonical attribution, and unresolved reasons. Raw page HTML is omitted from routine traces; expand individual JSON records or request the complete run snapshot when needed. Final Lab review uses the Creator's review structure as a read-only preview.

Runs checkpoint the browser draft. The Lab keeps up to 30 named checkpoints with author notes, stage prompts, reasoning, budgets, contract version, timestamp, and label. Loading one restores those settings for the administrator's current model. Cancelled or superseded runs cannot overwrite a newer revision. Lab draft state remains in the current browser.

Lab edits affect the current browser's draft. Creator uses the defaults stored in code. **Reset to code defaults** retains author notes and first saves the current draft as a checkpoint. Editing a stage invalidates the displayed run, so rerun it before interpreting results under the changed settings.

### SPARC live evaluation

**Improve prompt caching** in User Admin controls whether SPARC provider requests include a random session identifier for cache locality. It defaults to off and changes apply to subsequent requests. Provider-reported cache usage and cost describe returned usage; enabling the option does not guarantee a cache hit or lower total cost. Provider caching can also occur while it is off.

**Admin Tests** includes a live compound-interest dialogue evaluation. Select an available uploaded lesson/page, run the evaluation, and inspect graduation and robustness results. This diagnostic makes real OpenRouter requests through the administrator test service. Its results apply to the selected source and scripted cases; they do not certify every lesson or learner outcome.

Admin Tests uses the administrator's OpenRouter key, model, and reasoning configuration. It does not switch to the signed-in administrator's personal Profile key when the administrator configuration is missing. Correct the administrator settings before rerunning a failed configuration check.

The strict-schema preflight checks a small provider request before a larger evaluation. Read failure details and any not-run or evaluation-error rows: these are separate from a completed student simulation that fails to graduate. The preflight checks the configured request path at that time, rather than certifying future requests.

**Download SPARC live log** exports the latest result retained in that browser's local storage. Keep the source lesson/page and run details with the result when comparing evaluations.

### Deployment readiness

Before deployment, run **Deployment Readiness** in Admin Tests and require `tdf.expressions` to pass. The result identifies invalid authored expressions by TDF ID and field path, with bounded counts and an omitted-failure count when needed. Correct the authored field and rerun the check; the result does not expose formula text or learner records. See [Learning Algorithms](Learning-Algorithms-Reference) for the supported expression language.

### Recoverable system warnings

Open **Admin Tests → Recoverable system warnings** as an administrator. The log shows the newest 50 records. Use **Older warnings** for earlier pages and **Refresh** to return to the newest records. It is a bounded client diagnostic log. Study-only accounts and private experiment sessions skip this telemetry. A missing entry means only that the log has no corresponding report.

`sparc.staleQuestion` records rejected outdated choice submissions. Its structured
details include submitted/current/displayed question IDs, the clicked node, cycle
IDs, stale-state flags, transition count, and the button's presence/disabled/selected
state before submission becomes pending. These records omit learner answers and
instructional text. Reporter identity and collection time are assigned by the server;
the state itself is client-reported. Reporting does not change saved progress or the
original rejection.

AutoTutor citation mismatches (wrong conversation references or quotation text) are recorded here while the learner continues with the AI's unchanged score. Each event includes its time, lesson reference when available, and mismatch count. Student answers and quotations are not copied into this log. Events are client-reported diagnostics, not independently verified scoring findings. Diagnostic delivery is best effort and cannot stop the learner's session.

Output-limit warnings record the operation, field, measured size, limit, attempts, and outcome. Failed removal checks record the number of references and a bounded redacted error. For the separate error-report and browser logging data flows, use [What Data MoFaCTS Handles](Data-Privacy-IRB-FERPA-Notes#what-data-mofacts-handles).


## Related workflows

- <a id="Lessons"></a> [Find lessons and practice](Student-Overview#learning-dashboard)
- <a id="Content-Upload"></a><a id="content-upload"></a> [Upload a package](Quick-Start-Content-Creation#step-4-upload-the-package)
- <a id="Data-Download"></a><a id="data-download"></a> [Download trial records](Data-Output#overview)
- <a id="Class-Edit"></a><a id="class-edit"></a> [Create a class and sections](Class-Setup-and-Assignment-Workflow#1-create-a-course-and-sections)
- <a id="TDF-Assignment-Edit"></a><a id="tdf-assignment-edit"></a> [Assign lessons](Class-Setup-and-Assignment-Workflow#3-assign-the-package-to-the-course)
- <a id="Instructor-Reporting"></a><a id="instructor-reporting"></a> [Review class activity](Class-Setup-and-Assignment-Workflow#instructor-reporting)
- <a id="Content-Generation"></a><a id="content-generation"></a> [Use the AI Content Creator](Quick-Start-Content-Creation#ai-assisted-creation)
- <a id="prolific-researcher-panel"></a> [Manage Prolific studies](Researcher-Guide#prolific-researcher-panel)

## See Also

- [Settings.json Reference](Settings-json-Reference) - Runtime configuration
- [Custom Help Page Setup](Custom-Help-Page-Setup) - In-app help
- [Data Output](Data-Output) - Student data downloads
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow) - Assignment workflow
- [Troubleshooting](Troubleshooting) - Issue triage
