# Site Administration

Use this guide to manage accounts, deployment settings, instructional assets, backups, and diagnostic tools. Start with [deployment](Remote-Install) and [runtime configuration](Settings-json-Reference) when establishing a site. For classroom and study work, use the [teacher workflow](Class-Setup-and-Assignment-Workflow) and [researcher guide](Researcher-Guide).

[Roles](#user-roles-and-permissions) · [Accounts](#user-admin) · [Logging](#admin-controls) · [Branding](#deployment-branding) · [Library](#shared-instructional-content-library) · [Backups](#backup-archives) · [Diagnostic tools](#diagnostic-tools)


<a id="User-Roles"></a>

## User roles and permissions

### Overview

MoFaCTS uses the `alanning:roles` package to implement role-based access control. See the [official documentation](https://github.com/alanning/meteor-roles/) for technical details.

### Role Assignment

On server startup, MoFaCTS reads configured role assignments through `mofacts/server/startup/serverStartup.ts`. The system adds any usernames (or email addresses) found in the configuration arrays to the corresponding roles.

**Important notes:**
- Role assignment logic will NOT remove users from roles on startup - only add them
- Server-side methods handle actual security enforcement
- Client-side role checks are for UI convenience only (not security)
- See `mofacts/server/methods/` for server-side security implementation details

### Available Roles

Common account roles are **admin**, **teacher** and **student**. Roles and content ownership serve different purposes:

- **Administrators** manage accounts, deployment provider settings, branding and system controls. Administrator role does not bypass lesson ownership in Data Download.
- **Teachers** create classes, assign uploaded lessons and use Instructor Reporting. Detailed trial exports require ownership of the lesson.
- **Students** launch their available lessons and view personal progress. Ordinary authenticated accounts can also create or upload their own content, subject to the site's quota and authoring requirements.

Owned, shared, public and valid class-assigned lessons contribute to learner visibility. Shared access allows the specified content workflow; it does not transfer ownership or grant another learner's history export.

Users who try to open a role-restricted page without the required role see an access-denied page instead of the protected tool:

![Access denied page](images/screenshots/15-access-denied.png)


<a id="User-Admin"></a>

## User Admin

User Admin is an administrator-only page. It includes deployment provider settings, a paginated account list and batch account import.

- **User list:** Filter accounts and use the page controls. Loading and error states distinguish an unfinished request from an empty result.
- **Role controls:** Administrators can add or remove admin and teacher roles using the row controls. Another administrator must remove your own admin role. If site settings grant the selected role, update those settings first, then remove the role here.
- **Delete:** Remove any deployment role settings for this account first. Review the account identifier in the inline confirmation. Deletion permanently erases its learner history and saved experiment progress.
- **Import user file:** Import the roster CSV to create new accounts. The summary lists rows skipped because the account already exists. Those users keep their passwords and existing course enrollments. New users join their course separately.
- **Compose News Email** opens a BCC draft with one current contact per account. Accounts sharing an address appear once. Review the draft in your mail app before sending.
- **Provider settings:** Set the deployment OpenRouter model/reasoning and provider keys through the controls described under [Administrator API keys](#administrator-api-keys).

Teachers use the [class and assignment tools](Class-Setup-and-Assignment-Workflow) for their teaching workflow.

### Administrator API keys

The administrator key controls report whether a stored OpenRouter, Google text-to-speech, or Google speech-recognition key can be decrypted for use. If decryption fails, the interface asks for a replacement. Enter the replacement through the existing provider key control. An encrypted value being present does not establish that the provider can be used; dashboard audio indicators also take key usability into account. This status does not independently verify provider acceptance or remaining credit.

<a id="Admin-Controls"></a>

## Admin Controls

The Admin Control Panel is available to users with the `admin` role. It provides server status information and persisted logging controls.

1. **Server Status**: Shows server storage utilization.
2. **Server Logging**: Controls MoFaCTS `serverConsole` output across server processes.
   - **Off**: Suppresses `serverConsole` output.
   - **Routine Server Logs**: Shows normal operational diagnostics. This is the default.
   - **Detailed Server Logs**: Includes routine diagnostics and level-2 trace messages.
3. **Browser Console Logging**: Controls MoFaCTS `clientConsole` output in authenticated browsers.
   - **Off**: Suppresses `clientConsole` output.
   - **Important Diagnostics**: Shows level-1 diagnostics.
   - **Detailed Trace**: Shows level-1 and level-2 diagnostics.

Logging selections are saved immediately. While a save is pending, that radio group is disabled and displays inline status. A successful save displays confirmation; a failed save restores the previous selection and displays the error.

## Deployment branding

Use **Theme → Branding and Landing Page** to edit the deployment Brand Profile: product and organization identity, icons, public sections and demos, translated copy, and legal/support destinations. Visual themes control appearance independently. Save or import a draft, inspect the preview and incomplete-language list, then choose **Publish Brand Profile**. Publication requires all ten supported interface languages and the required identity, icon, layout and legal fields. Public surfaces read only the published profile. JSON import/export supports reuse across installations; importing does not publish.

## Shared instructional content library

At the top of **Content**, select **Inspect instructional content library** to browse the single shared repository at `/sparcImageLibrary`. It contains images, explanations, feedback, support, and questions from across lessons. These controls are administrator-only.

Deployment does not automatically move shared library content between servers. The separate [fresh-library seed tool and operator guide](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/instructional-library-transfer.md) prepare a checksummed content/media bundle and seed an empty destination library only when explicitly applied. Learner records and credentials are excluded.

The library opens in **Topics**, with a representative thumbnail, semantic label, component count, and subgroup count per topic. Click a topic to see its subgroups, then click a subgroup to see its component thumbnails. Use the breadcrumb links to return to the parent subgroup, topic, or Topics overview. Inside a subgroup, thumbnails sort by type—**Explanation, Feedback, Image, Question, Support, Video passage**—then from closest to that subgroup's center outward within each type. This ordering stays consistent across **Show more components** pages. The label below each thumbnail identifies its component type; it does not show the KLI category. Video passages show YouTube poster thumbnails; opening a passage uses its saved start/end interval.

Click a thumbnail to inspect it above the grid; the selected thumbnail is highlighted. Text inspection displays rendered Markdown and saved answer choices. **Revise** updates the current item in place. There are no parent links or retained older revisions. Question revisions include the question text, answer options, and correct-answer markers. **Delete** permanently removes the component. Deletion removes the catalog item from future retrieval. Learner history and student-model values remain unchanged; reloading deleted content shows **Administrative removal** in its original field without a lesson error. Deletion receipts retain IDs only, not a content archive.

Image inspection retains the saved description, creation date and generator model. Click the inspected image to open its full-size view in a new browser tab, where normal browser zoom is available. Full-size viewing follows the existing authorization and security policy; see the [image-access contract](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/theme-presentation.md#library-image-access). **Delete** removes the image, its saved assets and support entries that depend on it. Video deletion likewise removes dependent support. **Revise image** accepts an administrator's PNG, JPEG, or WebP file of at most 8 MB; review its preview and description before **Save revision**. Use a replacement that serves the same instructional need. Replacement keeps one current catalog entry. No earlier image copies are retained.

The library follows the selected theme's fonts, text size, spacing, card surfaces, corner radii, and controls. Images and text can belong to the same semantic group. Topic and subgroup counts are selected automatically using the same clustering method at both levels. The hierarchy stops after two levels. Singleton topics are allowed; a topic with no supported split has one subgroup. Additions and deletions invalidate grouping; deletion removes the content from future retrieval. Topic and subgroup labels use the model and key configured in the Admin Control Panel, so rebuilding labels makes provider requests while subsequent visits use the saved grouping.

Retrieval uses the same canonical instructional-need encoding for saving and lookup, with embedding similarity deciding meaning and component type plus question response format restricting candidates. Past presentations remain in learner history. The same question can be selected on a later turn. There is no exact-context or calibration gate. See [Finding reusable instruction](SPARC-Instructional-Cycle-Specification#finding-reusable-instruction) for matching and resume behavior.

### Preparing a video catalog

Catalog preparation is an explicit administrator action: choose a package in Content
and click **Build video catalog**. The build action and KC-limit control appear only
for a selected SPARC package or condition with an authored AutoTutor page; other lesson
types are rejected by the server as well. **First KCs (blank = all)** can limit preparation
to the first N authored targets; failed targets count toward this limit.
It is never performed automatically on upload,
package update, or lesson startup. Each authored expectation
and misconception seeds one search using its complete authored KC text unchanged,
yielding only the top captioned, embeddable video. Package titles and condition labels
are omitted from the query; KCs are not summarized or screened.
Repeated videos share a transcript. Supadata fetches existing captions only; unavailable
captions, empty searches, and transcripts without useful passages are reported as
failures for the current build without trying another video. They are not persistent
exclusions and may be tried again by a later explicit build. Successful preparation
checkpoints remain reusable.

Before instruction, the configured dialogue model identifies coherent passages of at
most 30 seconds through caption IDs. Code determines their timestamps and stores their
embeddings in the shared instructional library, with originating package/KC provenance.
Video passages are included in library listings and topic/subgroup browsing.
Their thumbnails use YouTube poster images, and playback opens at the saved snippet
interval. These browsing groups do not restrict instructional retrieval.
Those origins do not permanently assign clips to KCs. Saved preparation checkpoints
allow the explicit action to resume without repeating completed downloads or embeddings.

## Backup archives

Administrators use the backup tool to inspect archive jobs and their available actions. A failed job can still have an archive file. **Delete** is available for complete, verified, or failed backup jobs with an archive filename; type `DELETE` and choose **Confirm**. Deletion removes the archive while preserving its registry history. Failed status does not establish that an archive is restorable: restore is offered only for complete or verified backup jobs. Review the manifest and verification result before treating an archive as a recovery source.

Restore validates dashboard history positions before replacing database collections. It preserves learner history and personal lesson settings, reconciles committed history counters, and clears derived dashboard totals and processed positions so the next dashboard entry reconstructs them from the restored data. Normal later visits process only new activity. Invalid or duplicate committed history sequences fail restore preparation; they are not silently renumbered.

## Diagnostic tools

### AI Content Prompt Lab

Open the **AI Content Prompt Lab** in Admin Tests to inspect the same pipeline used by the content creator. It uses the administrator's selected model and exposes stage instructions, reasoning, output budget, schema, request traces, source decisions, unresolved items, and review. Runs make real provider requests. Stage retry reuses validated upstream results and rebuilds downstream results; named checkpoints and drafts remain in the current browser. A trace or checkpoint does not publish a lesson. See [Quick Start: Content Creation](Quick-Start-Content-Creation#ai-assisted-creation) for the author-facing workflow.

The nine editable AI stages cover request interpretation, table generation/formatting, list-page selection, list-region selection, source-field selection, definition generation, direct-image evaluation, detail-link selection, and detail-image evaluation. The administrator model is shown read-only. Each stage exposes its instructions, effective reasoning, visible-output budget, and strict schema.

Inspect a stage's input, exact non-secret request, parsed response, validation, and provider-supplied usage or cost before retrying it. Source traces show candidate IDs and rationales, the direct/detail/pattern route, canonical attribution, and unresolved reasons. Raw page HTML is omitted from routine traces; expand individual JSON records or request the complete run snapshot when needed. Final Lab review uses the Creator's review structure as a read-only preview.

Runs checkpoint the browser draft. Named checkpoints retain author notes, stage prompts, reasoning, budgets, contract version, timestamp, and label. Loading one restores those settings without changing the administrator model. Cancelled or superseded runs cannot overwrite a newer revision. Provider calls and results are not stored as a server-side Lab draft.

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

Persisted citation warnings contain counts and a lesson reference. The admin-controlled browser logger at verbosity level 1 contains structural citation summaries, without quotations, learner answers or dialogue excerpts. Speech-recognition diagnostics also omit transcripts and answer grammar while retaining counts, timings and acceptance outcomes. Level 0 remains silent. Learner content needed for scoring and saved progress retains its existing storage and access rules.

Open **Admin Tests → Recoverable system warnings** to inspect minor recoverable events reported by the application. The log shows the newest 50 records; use **Older warnings** for earlier pages and **Refresh** to return to the newest records. Only administrators can read it.

`sparc.staleQuestion` records rejected outdated choice submissions. Its structured
details include submitted/current/displayed question IDs, the clicked node, cycle
IDs, stale-state flags, transition count, and the button's presence/disabled/selected
state before submission becomes pending. These records omit learner answers and
instructional text. Reporter identity and collection time are assigned by the server;
the state itself is client-reported. Reporting does not change saved progress or the
original rejection.

AutoTutor citation mismatches (wrong conversation references or quotation text) are recorded here while the learner continues with the AI's unchanged score. Each event includes its time, lesson reference when available, and mismatch count. Student answers and quotations are not copied into this log. Events are client-reported diagnostics, not independently verified scoring findings. Diagnostic delivery is best effort and cannot stop the learner's session.

The log contains events reported to it; it does not reconstruct unreported past events.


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
