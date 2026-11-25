# Create and test a lesson

Create a package, upload it in **Content**, and test it from **Practice**. Use the same workflow for personal practice, class materials, or a research study.

## What You Need

Every lesson package starts with:

1. a TDF file that defines lesson structure and behavior
2. a stimulus file that contains prompts, answers, and media references

The easiest starting point is to download an existing example package and modify it.

[Create and test](#create-and-test-a-lesson) · [Manual and AI creation](#other-ways-to-create-content) · [Imports and media](#import-formats-and-media) · [Access and ownership](#lesson-access-and-ownership) · [Package identity](#package-identity-copies-and-updates) · [SPARC editing](#editing-a-sparc-document) · [Existing attempts](#updating-content-that-has-existing-attempts)

<a id="default-workflow"></a>

## Create and test a lesson

### Step 1: Download an Example

Sign in to an ordinary account and set a public display name in [Profile](Profile-and-Account-Menu#public-profile). Open **Content**. Use the minimal files below, or download an available example package to study its layout.

![Content Manager page](images/screenshots/07-content-upload.png)

### Step 2: Start with the Smallest Possible Lesson

Save this TDF as `my-first-lesson.json`. The owner can practice it with `userselect: "false"`. To publish it after testing, use the lesson's [visibility control](#lesson-access-and-ownership).

```json
{
  "tutor": {
    "setspec": {
      "lessonname": "My First Lesson",
      "userselect": "false",
      "stimulusfile": "my-questions.json"
    },
    "unit": [
      {
        "unitname": "Practice",
        "learningsession": {
          "clusterlist": "0-0",
          "unitMode": "distance"
        },
        "deliverySettings": {
          "drill": 30000,
          "correctprompt": 1000
        }
      }
    ]
  }
}
```

Save the matching stimulus file as `my-questions.json`.

```json
{
  "setspec": {
    "clusters": [
      {
        "stims": [
          {
            "display": {
              "clozeText": "The capital of France is ______."
            },
            "response": {
              "correctResponse": "Paris"
            }
          }
        ]
      }
    ]
  }
}
```

### Step 3: Edit the files

Change the lesson name and the prompt and answer content, then save both files. Keep the TDF responsible for unit order and settings, and the stimulus file responsible for content. For SPARC pages, follow [Editing a SPARC document](#editing-a-sparc-document).

The content editor preserves other stimulus metadata, including SPARC pages, when you edit clusters. It also preserves a condition root's source structure without adding runnable units from displayed defaults. Download and review the resulting package after substantial edits, especially when it combines document pages, ordinary clusters, and condition families.

### Step 4: Upload the Package

1. Put the TDF, stimulus file, and any referenced local media together in a ZIP.
2. Open **Content**. Under **Upload MoFaCTS Package (.zip)**, drop the ZIP or click **Drop files here or click to browse**.
3. Wait for processing and inspect the result before opening the lesson.

For an existing lesson, use its downloaded package so the upload retains the assigned identity. Review the update confirmation before proceeding. [Package identity, copies, and updates](#package-identity-copies-and-updates) explains condition families, copies, and repair errors.

![Annotated upload workflow](images/workflows/upload-package-annotated.svg)

The figure shows where to select the ZIP, sample contents, and a successful upload message.

### Step 5: Test the Lesson

1. Find the lesson in **Practice**.
2. Choose **Start** for a new attempt or **Continue** if the lesson already shows saved work.
3. Verify the prompt and any media appear.
4. Submit a known answer and check the result and feedback allowed by that unit. Leave through the learner’s save control and reopen the lesson to check resumption if your workflow uses it.
5. If you need trial data, confirm the attempt appears in [Data Download](Data-Output#choose-what-to-download).

See [the Practice dashboard](Student-Overview#learning-dashboard) for lesson search, statistics and availability indicators.

## Other ways to create content

### Guided manual creation

Choose **Advanced: build manually** below **Create New Content**. Supply a public creator name in Profile if prompted.

1. In **Lesson Basics**, give the lesson a name and choose learning or assessment, with optional instructions. Enter instruction text if you include that introduction. Choose visibility and enter the authored language information. Set an experiment link name only if you intend to launch the lesson through the [Experiment Portal](Experiment-Routes).
2. In **Card Format**, choose the prompt media and typed or multiple-choice responses. Enter the desired card count. For multiple choice, choose fixed or random option order. For typed answers, decide whether case and accents must match.
3. In **Audio and Display**, choose whether the lesson uses recognition or spoken prompts and feedback. Check the [speech configuration](Audio-and-Speech-Settings#api-key-usage) before relying on it. The same step sets time and score display, optional practice timing, and tags.
4. In **Starter Content**, fill blank rows, duplicate and edit a sample row, or paste a table. Match the displayed column order. Pasted rows use tabs, pipes, or commas as plain separators. Use tabs to keep commas inside a prompt. A multiple-choice row needs the correct answer and three distractors. Use a working media reference for a media prompt.
5. In **Edit Draft**, review the TDF and stimulus tabs, then choose **Save and Continue** to build the ZIP. Choose **Download Package** or **Upload To MoFaCTS**. If you used local media filenames, add those files to the downloaded ZIP and upload the complete package. Follow the [testing steps](#step-5-test-the-lesson) after processing.

Use **Save Draft** or **Update Draft** to store work under your account before leaving. Keep the resulting draft URL for reopening. **Delete Draft** removes the saved work. **Save and Continue** builds the package in the current editor. A successful upload makes the lesson available according to its visibility and triggers removal of the saved draft.

![Manual content creator](images/screenshots/08-content-create.png)

On mobile, the content creator keeps the same step order in a narrower layout:

![Manual content creator on mobile](images/screenshots/13-content-create-mobile.png)

### AI-assisted creation

Use **Create New Content** on the Content page. An administrator configures the OpenRouter key, model, and reasoning controls for AI creation. Enter authoring notes, choose **Learning** or **Test**, and press **Submit**. A run creates text prompts or image prompts; correct responses are always text. The status area shows progress, and you can edit the generated title during review.

Text creation supports four source strategies:

- definitions for entries retrieved from a selected Wikipedia list;
- exact prompt/response pairs mapped from two retrieved table fields;
- a requested table generated in one call, up to 250 rows, with an external-verification notice;
- a pasted Markdown, CSV, TSV, or aligned-text table reformatted into clear prompt/response columns.

Source-based runs require selection from real pages and regions supplied by the application. Generated or provided tables must have valid rows, distinct nonblank prompts, and the requested count. A failed table is rejected as a whole; it is not silently replaced with a different source.

For a relationship already expressed in a source table, request the two fields directly—for example, state as prompt and capital as response. The field-mapping strategy copies those supplied row values into pairs. Blank selected values or duplicate prompts need correction in review.

Review every stimulus and correct response before saving. Image runs retain missing slots with a reason. Use file selection or drag/drop to replace an image during review; these uploads do not define the initial item list. The browser converts located and replacement images of up to 50 MiB to WebP, with a width of at most 1280 pixels. The completed package still has to meet the account's upload limit. Save becomes available when every required item is complete.

Resume a draft in the same browser and MoFaCTS account. The Creator keeps one working record and its images per account in that browser. It requires IndexedDB. A successful **Save** or explicit **Discard** clears the browser draft. Use a successful Save when you need to open the resulting lesson elsewhere.

The Creator reopens records created by its current working-record contract (version 5). Earlier storage versions are separate, and an incompatible record at the current storage key produces an error. Administrators can inspect stages in the [AI Content Prompt Lab](Admin-Reference#ai-content-prompt-lab).

## Import formats and media

Keep source formats and persisted uploads distinct:

- [Upload a package](#step-4-upload-the-package) accepts MoFaCTS `.zip` packages.
- **Import from Anki** analyzes `.apkg` in the browser and persists only the generated MoFaCTS `.zip`.
- **Import from Canvas/Common Cartridge** analyzes `.imscc` in the browser and persists only the generated MoFaCTS `.zip`.
- **Manage media** uploads image, audio, or video files directly into a specific lesson and stimulus set. If a filename is already present, the media list skips it. Use the lesson editor to replace the file in a specific field, or rename the new file to keep both. Delete Selected checks the entire selection before starting. If a selected file has disappeared, review the refreshed list and select again. The result shows how many deletions were confirmed.

Regular accounts have a soft limit of three lesson packages per UTC day. New uploads can start while the recorded count is below three. Packages already in progress can finish, even if that takes the count above three. Media uploaded separately do not use that allowance. The regular-account size limit is 10 MiB per file.

In the content editor, select an image thumbnail to inspect it at full size. Click the preview or press Escape to close it. You can drop a replacement image on its thumbnail or upload target. Review the saved question and downloaded package after replacing media.

### ZIP validation limits

During extraction, a package can contain up to 10,000 entries and expand to at most 2 GiB. Each JSON entry can be up to 64 MiB. Authored TDF and stimulus JSON share a combined 64 MiB limit. Each non-JSON entry can be up to 512 MiB. These limits apply in addition to the account's upload limit and any [simulation-specific limits](PhET-Simulation-Pilot#builds-and-ordinary-zip-upload).

### Import a Canvas quiz

1. In **Content**, open **Import from Canvas/Common Cartridge** and select a Canvas `.imscc` export containing quiz assessment metadata and QTI questions. Analyze it locally in the browser.
2. Select the quizzes to convert. Keep one lesson per quiz, or choose **Join into one system** and name the combined lesson. Review the supported and skipped question counts before continuing.
3. Review the draft TDF and stimulus content. The converter accepts multiple-choice, true/false, multiple-answer, and short-answer items. It extracts the prompt text and at most the first prompt image. Check for skipped items with missing images, unsupported types, or unresolved answers. If the source gives several correct choices, the converter joins them with semicolons into one correct response. For example, it emits `One;Two` and may show that combined string on a single button. Several accepted short answers are also joined into one string. Reauthor these items before assigning. Use the [ordinary alternative-answer syntax](Stimulus-files-(content)#answer-alternatives-and-displayed-feedback) for equivalent typed answers, or a [TutorScript select-many exercise](Introduction-to-TutorScript#semantic-exercises) when learners must select several separate choices.
4. Save the draft and review the package summary. Download the generated ZIP or upload it from the wizard. Test the resulting lesson before assigning it. [Test the lesson](#step-5-test-the-lesson)

### Review converted OLI material

The browser upload expects a MoFaCTS package. A project contributor can convert an extracted Open Learning Initiative export with the local `scripts/convert_oli_flat_module_to_sparc.ts` utility in the content repository. Its `--help` describes the source directory, module selection, and output directory. The converter writes lesson and stimulus files, with its conversion notes in a separate directory. Check the source files and notes for the modules you intend to use, then follow the normal ZIP upload and test the results as SPARC documents.

A missing required page stops conversion. Missing activity references or modules with no convertible content can produce visible diagnostic blocks. Resolve these in the source or the generated lesson before assigning it.

## Lesson access and ownership

Open **Content** from an ordinary signed-in account. The list shows lessons you own and lessons explicitly shared with you. A new installation assigns ownership to the uploader. For an owned lesson, select the root or condition you intend to edit before choosing **Edit Stimuli** or **Edit TDF settings**.

- **Public toggle.** The owner can change a saved root lesson's **Private / Public** switch in **Content**. Public lessons appear in **Practice** for signed-in learners. A package uploaded by a general learner starts private. If the switch is disabled, check the reason on the control. A condition family has one public switch on its root.

### Share a lesson

As the owner, open **Manage Access & Ownership…**. Under **Share With Users**, enter the existing account emails separated by commas and choose **Add**. Check **Shared Users** for the confirmed list. Use the remove control beside a recipient to revoke that grant. Sharing a condition root also updates its same-owner conditions. A missing or ambiguous email stops the add request so you can correct the list.

Shared users can practice the lesson and make a private copy from **Content**. Use the owner account for the browser's TDF and stimulus editors or to make a current package available to a collaborator. **Download Current Package** is restricted to the owner or an administrator. Lesson history has its own ownership checks. [Data Download permissions](Data-Output#overview)

### Transfer ownership

In **Manage Access & Ownership…**, enter the existing recipient's email under **Transfer Ownership**. Check the address before choosing **Transfer**, which takes effect immediately on success. The lesson and all of its conditions move together. The app stops if it finds mixed owners, missing conditions, or conflicting family membership. If the new owner should give you access afterward, arrange that with them before transferring.

The transfer keeps the lesson's IDs, access grants, assets, study assignments, and histories. It clears the family's saved speech-recognition, text-to-speech, and OpenRouter keys and disconnects the previous package ZIP. The new owner can download a current package and add replacement keys before testing delivery. Each exported lesson ZIP omits those provider keys.

MoFaCTS blocks transfer of a family linked to a Prolific study, including a completed study. To give someone ownership of the lesson content, choose **Copy** and transfer the copy. The original lesson keeps the study binding and participant records. [Existing study management](Researcher-Guide#existing-study-management)

## Package identity, copies, and updates

**Make private copy** creates a separately owned lesson with fresh IDs. Copying a condition root copies the complete family and points the new root to the new conditions. Condition counts start at zero. The copy clears sharing, demo markers, the experiment target, and the original ZIP link. It keeps the existing media references and generates its own ZIP on download. Its trash action works before or after download. A source owner copying their own lesson keeps the lesson keys. Copying someone else's lesson omits them. Add credentials and a new `experimentTarget` where needed and test before opening a study.

Top-level `tdfId` is the portable identity of a TDF. A first import without an ID or with an ID absent from the site receives a fresh identity, including an import after lesson deletion. An existing ID you own or have explicit access to manage can produce an update plan. Review the confirmation carefully since the update changes the same installed lesson. Use the package downloaded from MoFaCTS for later updates because it includes the assigned IDs and the root's `conditionTdfIds`.

For separate media uploads, select the owning lesson before choosing or dropping the file. If an older browser reports `invalid-upload-target`, reload Content. Existing type-mismatched media links are repaired by a bounded startup process only when their recorded lesson and identifier match; unresolved records require review. Do not upload a duplicate to repair a missing preview. Operators can inspect the [media identity and repair guide](https://github.com/memphis-iis/MoFaCTS/blob/main/docs/content-media-identity.md).

Use **Import as copy** when you want a separate lesson family. It assigns new IDs to every TDF and remaps the root's `conditionTdfIds`, preserving the source records. Remove or change any `experimentTarget` already owned by another available root before importing the copy.

An update confirmation refers to one expiring server preflight plan. If content or the package changes, the plan expires, or a different account tries to use it, the server rejects the update before writing content. Obtain a fresh preflight and review its confirmation again.

For a condition experiment, the package owns the whole family. The root has ordered `condition` and `conditionTdfIds` arrays and no `tutor.unit`; each child has a nonempty runnable `unit`. These relationship fields are hidden/read-only in the JSON editor. Download the current package before changing the family, then reupload the complete package. You may add or reorder conditions, but you cannot remove an established member or delete a referenced child separately. Whole-family deletion remains available through its explicit confirmation. Deletion makes its learner history and resume data unavailable while retaining the records in the database. A later upload starts fresh, with new identities for the family. Updating a system that still exists preserves its identity and attempts.

If Content Manager reports that a lesson requires identity repair, do not add IDs by guessing or rename files to work around it. The root remains unavailable until the server's bounded identity migration resolves every member uniquely or an administrator applies an explicit dry-run-validated repair mapping.

<a id="minimal-mental-model"></a>

## Authoring reference

The Tutor Definition File (TDF) describes a lesson. Its `setspec` holds lesson-wide options, `unit` sets the sequence of sections, and `deliverySettings` controls timing, feedback, and response behavior. The stimulus file supplies prompts and answers. The `stimulusfile` setting names that file.

- Look up fields, supported units, and settings examples. [TDF field reference](Content-Creation-Reference-Tables)
- Look up prompt, response, and media syntax. [Stimulus files](Stimulus-files-(content)#prompt-examples)
- Import an existing Anki deck. [Anki Import Guide](Anki-Import-Guide)
- Convert supported Canvas quiz items. [Import a Canvas quiz](#import-a-canvas-quiz)

## Practical Rules

Uploaded provider-key fields must contain nonblank strings matching the provider's key format. Placeholders, malformed keys, and empty key fields are rejected. Omit a lesson credential when you want to use the applicable personal or administrator configuration. New values are trimmed and encrypted on the server before save. Keep packages containing provider credentials private. Check provider availability through the intended lesson workflow. [Speech credentials](Audio-and-Speech-Settings#api-key-usage) · [OpenRouter configuration](AutoTutor-Sessions#openrouter-configuration)

For an existing lesson, the owner's **Edit TDF settings** editor shows key status without revealing the saved value. Leave an already configured field blank to retain its key. Enter a replacement to change it, or remove the configured field through **Edit Properties** and save to clear it.

For classroom rollout, verify the assignment in the intended class and section. [Verify the student view](Class-Setup-and-Assignment-Workflow#4-verify-the-student-view)

## Editing a SPARC document

Open the lesson's SPARC editor and select the page to edit. The Visual Editor presents a node palette, the rendered document, and controls for the selected node. Select text or an input on the canvas to edit its authored value. Turn on **Show node hierarchy** when a nested node is difficult to select. A group organizes its children; add a text or HTML node inside the group to create a visible heading.

Rich-text tools support headings, emphasis, underline and strikethrough, subscript and superscript, lists, quotations, code, alignment, theme colors, highlighting, and links. Image controls take a source URL and alt text. Embedded frames require HTTPS; a localhost address refers to each learner's computer and cannot expose an author-only service. Tables have row and column controls. Undo, redo, and HTML source view support detailed editing.

Rich HTML is sanitized. Use supported theme classes and attributes; inline event handlers and arbitrary styles are not accepted. A task-list checkbox inside rich text is display content. Use an interactive SPARC node when the learner should enter an answer.

### Editing rules for a selected node

The selected-node **Production Rules** panel lists rules referring to that node. Choose a rule template from the catalog, then **Add Rule for Selection**. The editor creates a rule scoped to the node's interface event. Complete its conditions, tests, and effects before saving. **Add Catalog Part** adds a fact condition, comparison test, or effect, while the rule JSON field permits direct editing. The document-wide Production Rules tab provides access to the complete rule collection.

These controls write the executable top-level `productionRules` array. They are for authored-rule SPARC documents. For an AutoTutor document, choose its instructional controller and author the targets; the runtime supplies its rules.

Build a response rule around the evidence you want to recognize and the feedback you want to provide:

| Intended response | Rule construction |
| --- | --- |
| Correct answer | Test the input, classify it as correct, set node correctness, and send feedback. Add KC credit or model practice when appropriate. |
| Specific wrong answer | Match the known answer and explain the particular error. |
| Other wrong answer | Exclude all configured correct and specific-error matches before giving general feedback. |
| Misconception | Match evidence for the misconception, classify it as `buggy`, and supply corrective feedback. |
| Hint request | Match the hint action, send the hint, and record the relevant state. |
| Procedural step | Check the step, assert any fact needed by the next step, update the display, and record practice. |
| Reveal or update | Write state to the selected node or another explicitly addressed node. |

Expressions use the language's `literal`, `variable`, and `function` objects. A formula must bind every referenced variable through its conditions. For example, a least-common-denominator test using `lcm(d1, d2)` first binds `d1` and `d2` from a problem fact. Fraction-addition rules can also use `multiply(d1, d2)` for a common-denominator product, `add(d1, d2)` to recognize the added-denominators error, `multiply(n, divide(D, d))` for a converted numerator, addition for the converted numerator sum, and `gcd` in reduction. These expressions are represented as structured JSON, rather than executable formula text.

The [TutorScript language reference](Introduction-to-TutorScript#language-reference) defines the exact conditions, expressions, effects, model mappings, and progress-display options. Keep node IDs stable, check that every message points to the intended node, and ensure model-practice references resolve to actual clusters. Native controls already emit node actions; explicit SAI mappings are needed when a rule uses a custom selection name or path.

Before assigning the document, test correct and incorrect answers, hints and document growth, then reopen the same attempt to check continuation. Use the [OLI conversion checks](#review-converted-oli-material) for converted Open Learning Initiative material.

## Updating Content That Has Existing Attempts

The inline **Update Content** confirmation warns when an update reduces questions or question groups, or changes the authored unit sequence. The same review applies to direct ZIP uploads, converted Anki/IMSCC packages, manual package creation, and lesson/question/SPARC editor saves.

Questions are considered reduced when there are fewer clusters, fewer total `stims`, or fewer `stims` at any existing cluster position. A unit change means the exact ordered authored `unitname` list differs, including additions, removals, reordering and renaming. Generated adaptive units are not compared. Changes only to wording, answers, video URLs or adaptive rules do not trigger either warning.

Cancel keeps the stored content unchanged. Proceed applies the owner-approved proposal. Existing attempts may be disrupted, and the owner is responsible for deciding whether the change is appropriate. These warnings do not inspect learner histories or predict exact compatibility: same-count question replacement and movement between identically named/unnamed units are not detectable by the selected comparison.

If content changes after review, the confirmed save is rejected. Reload current content, review your proposal again, and confirm its current revision. Package integrity, ownership, expiry, cancellation and rollback protections still apply. Server startup content imports assume review has already occurred.

Learners keep saved positions, mappings and frozen adaptive sequences after updates. Usable saved state continues. A missing unit or question, invalid/missing mapping, or missing/invalid/wrong-lesson adaptive artifact produces a specific error for owner review. The system does not restart an attempt or reset saved progress automatically.
