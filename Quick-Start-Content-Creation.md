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

Sign in and open **Content**. Use the minimal files below, or download an available example package to study its layout.

![Content Manager page](images/screenshots/07-content-upload.png)

### Step 2: Start with the Smallest Possible Lesson

Save this TDF as `my-first-lesson.json`. The owner can practice it with `userselect: "false"`. Set the field to `"true"` to make it public to signed-in learners.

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
          "drill": "30000",
          "correctprompt": "1000"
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

1. zip the TDF and stimulus file together
2. go to **Content Upload**
3. click **Upload Package**
4. wait for processing to complete

For an existing lesson, use its downloaded package so the upload retains the assigned identity. Review the update confirmation before proceeding. [Package identity, copies, and updates](#package-identity-copies-and-updates) explains condition families, copies, and repair errors.

![Annotated upload workflow](images/workflows/upload-package-annotated.svg)

Annotations:
1. Upload Package button
2. Selected zip package contents
3. Successful upload confirmation

### Step 5: Test the Lesson

1. find the lesson on the dashboard
2. click **Start**
3. verify the prompt displays correctly
4. verify any media resolves
5. if you need trial data, confirm the attempt appears in [Data Download](Data-Output#overview)

![Annotated practice dashboard workflow](images/workflows/practice-dashboard-annotated.svg)

Annotations:
1. Lesson row
2. Start or Continue action
3. Practice statistics

## Other ways to create content

### Guided manual creation

To open the guided manual content creator, choose **Content** in the sidebar, then **Advanced: build manually** below **Create New Content**. This opens the existing step-by-step creator. If your account needs a public creator name, MoFaCTS first directs you to Profile to supply it.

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

Review every stimulus and correct response before saving. Image runs retain missing slots with a reason. Use file selection or drag/drop to replace an image during review; these uploads do not define the initial item list. Located and replacement images are converted in the browser to WebP. Save is blocked until every required item is complete.

One working record and its images are kept in this browser's IndexedDB. Reloading this browser can resume it. A successful **Save** or explicit **Discard** clears it. The server processes authenticated AI calls and the final package save; it does not store working drafts or draft images. Administrators can inspect the pipeline through the AI Content Prompt Lab in Admin Tests.

Current working records use contract version 5. An older or invalid record is rejected rather than silently converted into a different source workflow. Browser-local draft retention is separate from a lesson saved on the server.

## Import formats and media

Keep source formats and persisted uploads distinct:

- **Upload Package** persists MoFaCTS `.zip` packages only.
- **Import from Anki** analyzes `.apkg` in the browser and persists only the generated MoFaCTS `.zip`.
- **Import from Canvas/Common Cartridge** analyzes `.imscc` in the browser and persists only the generated MoFaCTS `.zip`.
- **Manage media** uploads image, audio, or video files directly into a specific lesson and stimulus set. If a filename is already present, the media list skips it. Use the lesson editor to replace the file in a specific field, or rename the new file to keep both. Delete Selected checks the entire selection before starting. If a selected file has disappeared, review the refreshed list and select again. The result shows how many deletions were confirmed.

Regular accounts have a soft limit of three lesson packages per UTC day. New uploads can start while the recorded count is below three. Packages already in progress can finish, even if that takes the count above three. Media uploaded separately do not use that allowance. The regular-account size limit is 10 MiB per file.

In the content editor, select an image thumbnail to inspect it at full size; click the preview or press Escape to close it. You can drop a replacement image on its thumbnail or upload target. Review the saved question and downloaded package after replacing media.

## Lesson access and ownership

Content lists lessons you own and lessons explicitly shared with you. Any authenticated account can open it. Upload assigns ownership to the uploader. Select a lesson or its condition before choosing **Edit Stimuli**.

- **Public toggle**: Public learner visibility is controlled by `content.tdfs.tutor.setspec.userselect`. When this value is `"true"`, the lesson appears on learner dashboards for authenticated users.
- **Accessor management**: Owners can explicitly share content without transferring ownership. Shared users can access that content in Content Upload, but ownership controls remain owner-only. Every newly exported lesson ZIP omits speech recognition, text-to-speech and OpenRouter keys, including when the owner downloads it. Transferring a lesson clears those keys from the entire family. Configure replacement keys in the lesson editor after transfer.

## Package identity, copies, and updates

**Make private copy** creates a separately owned lesson with fresh IDs. Copying a condition root copies the complete family and points the new root to the new conditions. Condition counts start at zero; configure a new `experimentTarget` before using a study link. The copy refers to the existing media and generates its own ZIP on download. Its trash action works before or after that download.

Top-level `tdfId` is the portable identity of a TDF. An ID-less first import or an incoming ID that is absent from the system receives a fresh identity. This includes re-uploading a previously deleted system. An existing ID that you can manage produces an update plan requiring confirmation; another owner's ID is rejected. Filenames do not determine identity. Use the package downloaded from MoFaCTS for later updates because it includes the assigned IDs and the root's `conditionTdfIds`.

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

## Practical Rules

Uploaded provider-key fields must contain nonblank strings matching the provider's key format. Placeholders, malformed keys, and empty key fields are rejected. Remove the field to use the configured administrator key, or supply your intended provider key. New values are trimmed and encrypted server-side; encryption must succeed before save. Do not paste an encrypted server value into a new key field or share a package containing credentials. An upload validation result does not establish provider acceptance or available credit.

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

Before assigning the document, test correct and incorrect answers, hints and document growth, then reopen the same attempt to check continuation. If converted OLI material contains an unsupported-activity diagnostic, resolve the missing instructional content before assigning it. Converted content runs through the same SPARC document system.

## Updating Content That Has Existing Attempts

The inline **Update Content** confirmation warns when an update reduces questions or question groups, or changes the authored unit sequence. The same review applies to direct ZIP uploads, converted Anki/IMSCC packages, manual package creation, and lesson/question/SPARC editor saves.

Questions are considered reduced when there are fewer clusters, fewer total `stims`, or fewer `stims` at any existing cluster position. A unit change means the exact ordered authored `unitname` list differs, including additions, removals, reordering and renaming. Generated adaptive units are not compared. Changes only to wording, answers, video URLs or adaptive rules do not trigger either warning.

Cancel keeps the stored content unchanged. Proceed applies the owner-approved proposal. Existing attempts may be disrupted, and the owner is responsible for deciding whether the change is appropriate. These warnings do not inspect learner histories or predict exact compatibility: same-count question replacement and movement between identically named/unnamed units are not detectable by the selected comparison.

If content changes after review, the confirmed save is rejected. Reload current content, review your proposal again, and confirm its current revision. Package integrity, ownership, expiry, cancellation and rollback protections still apply. Server startup content imports assume review has already occurred.

Learners keep saved positions, mappings and frozen adaptive sequences after updates. Usable saved state continues. A missing unit or question, invalid/missing mapping, or missing/invalid/wrong-lesson adaptive artifact produces a specific error for owner review. The system does not restart an attempt or reset saved progress automatically.
