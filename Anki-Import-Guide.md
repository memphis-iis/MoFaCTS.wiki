# Anki Import Guide

Convert an existing Anki deck, review its field and media mapping, and save it as a MoFaCTS lesson. After import, use the shared testing and classroom-assignment workflows.

## What This Does

The wizard reads an Anki `.apkg` in your browser and builds a MoFaCTS ZIP with a TDF and stimulus file for each mapped lesson, plus referenced media. You can download the new ZIP or send it to the standard upload workflow.

## Before You Start

- Sign in and open **Content**.
- Have a complete local deck export and identify the note fields that will become prompts and answers.
- Include referenced media in the export. Use the [package limits](Quick-Start-Content-Creation#import-formats-and-media) when preparing a large import.

## Default Workflow

Open **Content**, choose **Import from Anki (.apkg)**, and select **Configure Anki Import**.

<a id="step-1-upload"></a>

### Step 1: Select and analyze the deck

Select the `.apkg` file and analyze it in the wizard. Legacy exports use `collection.anki21` or `collection.anki2` and a JSON media map. For the modern format, keep `collection.anki21b` and the Zstandard-compressed media map together in the original archive.

### Step 2: Setup

Review:

- deck/model name
- note/card/media counts
- detected field types
- sample previews

The importer selects the note type with the most notes and uses its raw fields. It creates one item per included note. Export each note type separately if you need all of them. Review cloze and other template-dependent notes carefully because the converter reads their underlying fields.

For each generated TDF:

1. set the TDF name
2. select the prompt field
3. select the response field
4. optionally limit the selected note type with zero-based ranges such as `0-999` or `0-499 1000-1499`. The importer orders notes by ID before applying the ranges.
5. make sure prompt and response are different fields

Choose a response field with the text you expect the learner to type. If the chosen field supplies only an image or audio file, the converter can use its filename as the response string. Review and replace it with an intended answer during draft editing.

### Step 3: Edit Draft

The wizard opens the generated draft in a workspace with:

- `TDF` tab for lesson parameters and structure
- `Content` tab for generated stimuli content
- `Reset to generated defaults`
- `Save and Continue`

The draft `Content` tab uses a windowed cluster editor so large imports stay responsive. The full draft remains in memory, but only a small cluster range is rendered at one time.

### Step 4: Package and Upload

Generate the package, then either:

- download the package for manual handling
- upload it to MoFaCTS immediately

Review any update confirmation before proceeding. See [Package identity, copies, and updates](Quick-Start-Content-Creation#package-identity-copies-and-updates) for how the upload identifies a new or existing lesson.

### Step 5: Test and use the lesson

Check the imported prompts, responses, and media using [Test the lesson](Quick-Start-Content-Creation#step-5-test-the-lesson). For classroom use, continue with [Class setup and assignment](Class-Setup-and-Assignment-Workflow).

## Data Handling and Limits

The generated ZIP is the saved output. Keep the original deck while editing and download the ZIP before leaving if you want to retain the converted lesson independently. For upload quotas and sizes, use the [shared package limits](Quick-Start-Content-Creation#import-formats-and-media). Use note ranges to split large imports without changing the source export.

## Media Handling Rules

The converter follows these media references:

- `<img src="...">`
- `[sound:filename]`

It maps Anki media index keys to filenames when possible. Missing media references can cause cards to be skipped.

## Why Cards May Be Skipped

Skipped counts can include:

- empty prompt
- empty response
- missing prompt media
- missing response media

Always review skipped-card warnings before publishing imported lessons.

## Output Structure

Single-config generation typically produces:

- `<Name>_TDF.json`
- `<Name>_stims.json`
- referenced media files

Multi-config generation bundles multiple such pairs into one package zip.

## Review the conversion

Spot-check the imported prompts and responses, including empty fields and media cards. Compare the result with the selected note type and review the skipped counts. Confirm prompts, answer scoring, and media in practice before assigning the lesson.

## Troubleshooting

- `No collection database found in .apkg file`: the export is incomplete or has an unsupported APKG archive layout
- `Unsupported APKG format` or a compression error: the archive's collection and media formats do not agree. Export a complete deck again from Anki; do not rename database entries or combine files from different exports.
- many skipped cards: the selected mapping likely includes empties or missing media refs
- upload succeeds but content looks wrong: re-run mapping with different prompt/response fields
- an update confirmation appears: check the lesson IDs and proposed changes; cancel if you intended a new import
