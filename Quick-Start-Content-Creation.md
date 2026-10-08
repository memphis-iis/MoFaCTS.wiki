# Quick Start: Content Creation

**Last Updated:** 2026-07-19 | **For:** Teachers & Content Creators

This is the canonical getting-started page for lesson authoring.

Use this page if you want the normal path:

1. make a simple lesson package
2. upload it
3. test it
4. assign it

Use advanced pages only after this flow works.

## What You Need

Every lesson package starts with:

1. a TDF file that defines lesson structure and behavior
2. a stimulus file that contains prompts, answers, and media references

The easiest starting point is to download an existing example package and modify it.

## Default Workflow

### Step 1: Download an Example

Log into your MoFaCTS instance and download a demo TDF package from Content Upload.

![Content Manager page](images/screenshots/07-content-upload.png)

### Step 2: Start with the Smallest Possible Lesson

Minimal TDF:

```json
{
  "tutor": {
    "setspec": {
      "lessonname": "My First Lesson",
      "userselect": "true",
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

Minimal stimulus file:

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

### Step 3: Edit the Files

1. change the lesson name
2. change the prompt and answer content
3. save both files

### Step 4: Upload the Package

1. zip the TDF and stimulus file together
2. go to **Content Upload**
3. click **Upload Package**
4. wait for processing to complete

MoFaCTS assigns each uploaded TDF a stable `tdfId` automatically. Authors do not add or edit this field. A hand-authored package without IDs always creates new content, even when its JSON filenames match an existing lesson. Use the package downloaded from MoFaCTS for later updates: current-package downloads include the assigned IDs, and reuploading one asks for a single confirmation before updating the matching lesson and condition TDFs.

An ID-bearing package cannot update content the uploader is not allowed to manage. Filenames remain display and ZIP-layout labels; they are not lesson or relationship identity.

For a condition experiment, the package owns the whole family. The root has ordered `condition` and `conditionTdfIds` arrays and no `tutor.unit`; each child has a nonempty runnable `unit`. These relationship fields are hidden/read-only in the JSON editor. Download the current package before changing the family, then reupload the complete package. You may add or reorder conditions, but you cannot remove an established member or delete a referenced child separately. Whole-family deletion remains available through its explicit confirmation.

If Content Manager reports that a lesson requires identity repair, do not add IDs by guessing or rename files to work around it. The root remains unavailable until the server's bounded identity migration resolves every member uniquely or an administrator applies an explicit dry-run-validated repair mapping.

![Annotated upload workflow](images/workflows/upload-package-annotated.svg)

Annotations:
1. Upload Package button
2. Selected zip package contents
3. Successful upload confirmation

To open the guided manual content creator, choose **Content** in the sidebar, then **Advanced: build manually** below **Create New Content**. This opens the existing step-by-step creator. If your account needs a public creator name, MoFaCTS first directs you to Profile to supply it.

![Manual content creator](images/screenshots/08-content-create.png)

On mobile, the content creator keeps the same step order in a narrower layout:

![Manual content creator on mobile](images/screenshots/13-content-create-mobile.png)

Use **AI Content Creator** for assisted authoring. An administrator first configures the OpenRouter API key, model, and baseline reasoning level in the **Admin Control Panel**. Enter authoring notes, choose a learning or assessment session, and press **Submit**. One run creates either text prompts or image prompts; responses are always text. While it runs, the green status region names the current pipeline stage and item. The Creator derives a short, space-preserving lesson title such as **Learn the 50 U.S. states** from the structured subject and extracted item count; you can edit it during review. Only the underlying package filenames replace spaces as needed. The Creator uses the same AI Content pipeline and request semantics as the Admin Prompt Lab through a Creator-scoped adapter; the proven Lab call path remains unchanged. Its separate interface is retained for author input, review, image replacement, and save.

The review shows each text stimulus or image slot and its **Correct response**. You can choose or drop a replacement image for an unresolved slot. Missing images remain visible with a reason, and final save is blocked until every required image is complete.

The creator keeps one overwrite-only working record and its images in this browser's IndexedDB. The server does not store AI drafts, revisions, or draft images; it is used to authenticate model calls and to process the final explicit save. The browser-local record resumes after reload and is cleared after a successful save or explicit discard.

MoFaCTS deterministically constructs a concise list search from the model-interpreted core subject, searches for a pre-existing Wikipedia page containing the requested list, and uses one table, list, or gallery on that page as the complete item set; the article title does not have to begin with **List of**. Page and region selection must choose one of the candidates supplied by the application. The model does not generate search queries, members, URLs, or filenames.

Text runs use one of two strategies. For a definition request, each source item remains the correct response and receives one succinct, answer-hiding definition. For a source-field request such as “show the state and answer with its capital” or “show the English Delphic maxim and answer with its number,” one bounded AI stage selects two real table columns and MoFaCTS constructs every pair deterministically from the exact row values. The mapping strategy makes no per-item definition calls.

For image runs, MoFaCTS resolves entries individually until one image succeeds. As each later item's canonical files are hydrated, response-bearing filenames are compared with the earlier validated images before that item's semantic image evaluation. When two filenames from different items in the same direct/detail branch establish the same pattern around the response, MoFaCTS predicts the current and remaining Wikimedia `File:` titles and accepts only canonical files returned by Wikimedia. One mismatching item does not disable later attempts, and the deterministic path makes no additional image-evaluation AI calls. Missing or technically invalid predictions and entries that failed during pattern discovery are collected first, then receive one attempt through the ordinary per-item direct-list/detail-page flow. Every resolved file still requires an allowed license, complete attribution, supported image data, successful download, and browser WebP conversion. Missing items remain visible for manual completion; image selection and drag/drop are review-time replacements and never define the item list.

Keep source formats and persisted uploads distinct:

- **Upload Package** persists MoFaCTS `.zip` packages only.
- **Import from Anki** analyzes `.apkg` in the browser and persists only the generated MoFaCTS `.zip`.
- **Import from Canvas/Common Cartridge** analyzes `.imscc` in the browser and persists only the generated MoFaCTS `.zip`.
- **Manage media** uploads image, audio, or video files directly into a specific lesson and stimulus set.
- AI working images remain only in browser-local storage until the final package save.

### Step 5: Test the Lesson

1. find the lesson on the dashboard
2. click **Start**
3. verify the prompt displays correctly
4. verify any media resolves
5. verify one test attempt appears in export data

![Annotated practice dashboard workflow](images/workflows/practice-dashboard-annotated.svg)

Annotations:
1. Lesson row
2. Start or Continue action
3. Practice statistics

![Learning dashboard lesson list](images/screenshots/05-learning-dashboard.png)

## Minimal Mental Model

Keep these boundaries straight:

- `setspec` is lesson-wide configuration
- `unit` controls one section of the lesson
- `deliverySettings` controls timing, feedback, answer controls, and display behavior
- the stimulus file contains the actual prompt and response content

## Common TDF Fields

This is a subset of the fields most authors need. Use [Content Creation Reference Tables](Content-Creation-Reference-Tables) for the full reference.

| Field | Required | Description |
|-------|----------|-------------|
| `lessonname` | Yes | Full display name |
| `userselect` | Yes | Show the lesson on the dashboard |
| `stimulusfile` | Yes | Filename of the stimulus file |
| `lfparameter` | No | Open-response match tolerance |
| `audioInputEnabled` | No | Enable speech recognition |
| `audioPromptMode` | No | Generated spoken-audio mode: `silent`, `question`, `feedback`, or `all` |

## Units

Most authors need only these unit ideas:

- instruction-only unit: shows `unitinstructions` or `picture`, then continues to the next unit
- learning session (`learningsession`): adaptive practice
- assessment session (`assessmentsession`): fixed quiz or test
- video session (`videosession`): video playback with optional checkpoint questions
- AutoTutor session (`autotutorsession`): conversational tutoring using an authored `autoTutor` script

H5P content is no longer accepted for authoring or package upload. Historical H5P learner records remain readable and exportable, but H5P activities cannot be launched.

Example instruction unit:

```json
{
  "unitname": "Welcome",
  "unitinstructions": "<p>Welcome. Click Continue when ready.</p>"
}
```

Use this form when the unit is only an instruction screen. To show instructions before practice or video playback, put the same `unitinstructions` field on a learning, assessment, or video unit.

Example bundled instructions before a session:

```json
{
  "unitname": "Practice",
  "unitinstructions": "<p>Answer each prompt. The system may repeat difficult items.</p>",
  "learningsession": {
    "clusterlist": "0-9",
    "unitMode": "distance"
  },
  "deliverySettings": {
    "drill": "30000",
    "correctprompt": "1000"
  }
}
```

The same `unitinstructions` pattern can be used on `assessmentsession` and `videosession` units.

## Common Delivery Settings

This is a subset of the most-used settings. Use [Content Creation Reference Tables](Content-Creation-Reference-Tables) for the full reference.

| Setting | Description | Example |
|-----------|-------------|---------|
| `drill` | answer time limit in ms | `30000` |
| `correctprompt` | correct-message duration in ms | `1000` |
| `reviewstudy` | review duration after wrong answer | `6000` |
| `fontsize` | stimulus font size in pixels | `24` |
| `displayTimeoutBar` | show timeout progress bar | `true` |
| `displayPerformance` | show performance/status block | `true` |

## Common Prompt Types

### Fill-in-the-Blank

```json
{
  "display": {
    "clozeText": "The powerhouse of the cell is the ______."
  },
  "response": {
    "correctResponse": "mitochondria"
  }
}
```

### Image-Based

```json
{
  "display": {
    "imgSrc": "heart-diagram.jpg"
  },
  "response": {
    "correctResponse": "aorta"
  }
}
```

### Multiple Choice

Set `buttontrial: "true"` in the unit and provide `response.responses` in the stimulus entry:

```json
{
  "display": {
    "text": "What is 2 + 2?"
  },
  "response": {
    "correctResponse": "4",
    "responses": ["3", "4", "5", "6"]
  }
}
```

## Common Starting Recipes

### Spelling-Tolerant Lesson

```json
"setspec": {
  "lfparameter": "0.85"
},
"deliverySettings": {
  "allowPhoneticMatching": "true"
}
```

### Timed Quiz

```json
"deliverySettings": {
  "drill": "15000",
  "reviewstudy": "3000",
  "correctprompt": "500"
}
```

### Self-Paced Study

```json
"deliverySettings": {
  "drill": "0",
  "skipstudy": "true",
  "correctprompt": "1000"
}
```

## Before You Assign It

- test the lesson yourself
- confirm it appears in the intended class context
- confirm media works
- confirm one launch creates exportable data

## Use These Pages Only When Needed

- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow)
- [Anki Import Guide](Anki-Import-Guide)
- [Content Creation Reference Tables](Content-Creation-Reference-Tables)
- [Learning Sessions](learningsession-(learning-units))
- [Assessment Sessions](assessmentsession-(assessment-units))
- [Video Units and Adaptive Logic](videosession-(video-units-and-adaptive-logic))
- [AutoTutor Sessions](AutoTutor-Sessions)
- [H5P Trial Displays](H5P-Trial-Displays)
- [Stimulus Files](Stimulus-files-(content))
- [Audio and Speech Settings](Audio-and-Speech-Settings)

## Practical Rules

Do:

- start simple
- test before assigning
- use descriptive `unitname` values
- set `userselect: "true"` when students should see the lesson
- validate with one real student launch before broad rollout

Do not:

- assume missing media will silently fall back
- skip student-view verification
- treat this page as the full field reference
- make the first lesson more complex than necessary

## Updating Content That Has Existing Attempts

The inline **Update Content** confirmation warns when an update reduces questions or question groups, or changes the authored unit sequence. The same review applies to direct ZIP uploads, converted Anki/IMSCC packages, manual package creation, and lesson/question/SPARC editor saves.

Questions are considered reduced when there are fewer clusters, fewer total `stims`, or fewer `stims` at any existing cluster position. A unit change means the exact ordered authored `unitname` list differs, including additions, removals, reordering and renaming. Generated adaptive units are not compared. Changes only to wording, answers, video URLs or adaptive rules do not trigger either warning.

Cancel keeps the stored content unchanged. Proceed applies the owner-approved proposal. Existing attempts may be disrupted, and the owner is responsible for deciding whether the change is appropriate. These warnings do not inspect learner histories or predict exact compatibility: same-count question replacement and movement between identically named/unnamed units are not detectable by the selected comparison.

If content changes after review, the confirmed save is rejected. Reload current content, review your proposal again, and confirm its current revision. Package integrity, ownership, expiry, cancellation and rollback protections still apply. Server startup content imports assume review has already occurred.

Learners keep saved positions, mappings and frozen adaptive sequences after updates. Usable saved state continues. A missing unit or question, invalid/missing mapping, or missing/invalid/wrong-lesson adaptive artifact produces a specific error for owner review. The system does not restart an attempt or reset saved progress automatically.

For a fresh lesson that opens instructions directly, launch saves the initial question mapping before entering instructions. It uses the loaded lesson's canonical question clusters and existing shuffle/swap settings, and waits for persistence to succeed. Reloads reuse valid saved mappings. This prevents an introductory instruction-only unit from saving advancement before the mapping exists. Already affected saved attempts are not repaired or reset automatically; they need separate review under the ordinary resume checks.
