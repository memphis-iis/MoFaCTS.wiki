# Anki Import Guide

**Last Updated:** 2026-03-04 | **For:** Teachers and researchers

This guide explains the current Anki import workflow (`.apkg` -> MoFaCTS package).

Primary implementation files:

- UI entry point: `mofacts/client/views/experimentSetup/contentUpload.html`
- Wizard logic: `mofacts/client/views/experimentSetup/apkgWizard.ts`
- APKG conversion core: `mofacts/client/lib/apkgProcessor.ts`
- Package ingestion method: `mofacts/server/methods.ts` (`processPackageUpload`)

## What the Import Does

The wizard converts an Anki `.apkg` deck into a MoFaCTS package (`.zip`) containing:

1. TDF file(s)
2. Stimulus JSON file(s)
3. Referenced media files

You can then:

- download the generated package, or
- upload it directly into MoFaCTS from the wizard.

## Before You Start

- Use the **Content Manager** page.
- Keep deck file local (wizard analyzes it in-browser).
- Ensure your deck has stable prompt/response fields.
- Prefer embedded media references over remote links.

## Wizard Steps

Open **Content Manager** -> **Import from Anki (.apkg)** -> **Configure Anki Import**.

### Step 1: Upload

Select a `.apkg` file. The wizard reads deck SQLite database (`collection.anki21` or `collection.anki2`).

### Step 2: Preview

Review:

- deck/model name
- note/card/media counts
- detected field types (`text`, `image`, `mixed`, `audio`)
- sample values/previews

Analysis uses the most-used note model in the deck as primary mapping basis.

### Step 3: Configure

For each generated TDF:

1. Set TDF name.
2. Select **Prompt** field.
3. Select **Response** field.
4. Ensure prompt and response are different fields.

The current wizard UI supports up to 10 generated configs.

### Step 4: Generate and Upload

Generate package, then either:

- **Download Package** for manual handling, or
- **Upload to MoFaCTS** for immediate ingestion.

Existing package names can trigger overwrite confirmation.

## Data Handling and Limits

- Wizard analysis/conversion runs client-side in browser.
- Final upload goes through standard package pipeline (`processPackageUpload`).
- File collection allows `.zip` and `.apkg`.
- For non-teacher/admin users, upload quota and size limits apply in `DynamicAssets` policy.

## Media Handling Rules

Converter resolves media from:

- `<img src="...">`
- `[sound:filename]`

It maps Anki media index keys to filenames when possible. Missing media references can cause cards to be skipped.

Use canonical media references in generated content and validate media resolution before class assignment.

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

## Recommended QA After Import

1. Open imported lesson in Content Manager.
2. Spot-check prompt/response mapping for at least 10 cards.
3. Verify image/audio assets render in practice mode.
4. Confirm no unintended overwrite occurred.
5. Run a short student-flow test from login to completion.

## Troubleshooting

- `No collection database found in .apkg file`: deck export is incomplete or unsupported.
- Wizard shows many skipped cards: mapping fields likely include missing media refs or empties.
- Upload succeeds but content looks wrong: re-run mapping with different prompt/response fields.
- Overwrite prompt appears: rename TDF config and regenerate if overwrite is not intended.

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Content Creation and Posting](Content-Creation-and-Posting)
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow)
- [Troubleshooting](Troubleshooting)


