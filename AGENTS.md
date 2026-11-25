# MoFaCTS Wiki Agent Guide

## Purpose
- Repository: `C:\dev\MoFaCTS.wiki`
- Canonical user and developer documentation for MoFaCTS behavior, workflows, setup, and operational guidance.

## Sibling Repositories In This Workspace
- `C:\dev\MoFaCTS` (main codebase; application source lives under `mofacts/`)
- `C:\dev\mofacts_config` (config and content definitions)

The configuration repository is passive storage. MoFaCTS owns upload-time validation. Do not require manifests or run content audits there for storage, conversion, commits or pushes unless explicitly requested.

## When To Inspect Siblings
- If user-facing behavior or workflows change in code, inspect `C:\dev\MoFaCTS\mofacts` and update wiki pages accordingly.
- If configuration requirements, field names, schemas, or setup steps change, inspect `mofacts_config` and keep docs aligned.

## Cross-Repo Coordination Is Expected
- Do not assume this wiki is self-contained.
- Update docs to match current behavior and current config expectations.
- Remove obsolete or contradictory guidance rather than preserving parallel old and new narratives.
- `MOFACTS_CONFIG_REPO` and `MOFACTS_WIKI_REPO`, when set, must resolve to the canonical sibling paths above. Stop on a mismatch. If absent, verify and use those existing directories; absence alone is not a problem. Do not create substitute repositories.
- Consult the main repository's maintained `CHATGPT_CONTEXT.md` for background and historical decisions, then verify implementation claims against current source.

## Wiki Audits

- The last completed whole-wiki chronological application audit reached `194448e56b992fd6f2515b72a78d012ec7890984`. The predecessor ledger is in wiki Git history as `ce260d3:Wiki-Documentation-Audit.md`. For subsequent audits, inspect application commits in chronological order and record the reviewed range and documentation decisions in the commit or pull request. Keep the wiki focused on current guidance.
- Keep draft, source-verified, rendered, and published status distinct. A later commit can supersede an earlier contract; document the current behavior and record that relationship.
- After commit reconciliation, check every page for audience fit, redundant reading paths, internal links, examples, and navigation. Prefer one comprehensive page with an internal index over splitting a topic into many small pages.
- Preserve useful authoring detail. Keep implementation ownership and operational commands in clearly identified technical sections and role-appropriate pages.
- Stay on the current branch, preserve unrelated edits, and do not commit or push without explicit user instructions.

## Editorial completion requirements

The wiki is an audience-facing document. Do not publish dated implementation entries, test receipts, permission histories, commit summaries, relocation notes, or links whose purpose is to make readers reconstruct a topic from a development log. Extract useful knowledge and integrate it into its current topic. Keep the historical record in Git or the owning development records.

For a whole-wiki reorganization or editorial review:

1. Inventory every page and substantive section, including pages proposed for deletion and content hidden in comments. Keep a detailed, checkable review spreadsheet outside the wiki, with findings, disposition, canonical destination, source evidence, and separate completion states.
2. Read every in-scope page in full. A heading scan, search result, link check, or generated inventory does not count as reading or semantic review.
3. Give each substantive topic one authoritative home. Use the five audience paths: General Students, Enrolled Students, Teachers, Researchers, and Developers. Researchers own TDF and stimulus authoring; teachers and general students link to that guidance. Enrolled Students contains class-specific guidance and links shared student tasks without adding an authoring path.
4. Treat workflow, reference, and conceptual explanation as distinct purposes within coherent pages. Write explanations as connected prose. Use numbered steps for procedures and tables for lookup information. Preserve useful detail in comprehensive indexed pages instead of creating many small pages.
5. Record where useful information from each removed or rewritten section went. Remove information only when it is duplicated, demonstrably obsolete or incorrect, conjectural, or purely historical. Verify uncertain behavior against current source and explain unresolved evidence limits.
6. Read the resulting pages continuously after integration. Check audience fit, transitions, definitions, examples, duplication, and the complete reader journey. Structural checks do not replace this editorial pass.
7. Check internal links and anchors, image references, navigation from all five entry points, runnable example syntax, and rendered desktop/narrow layouts. Record what was actually checked and keep any unresolved item open.
8. Claim completion only when all in-scope sections have a disposition, preservation is reconciled, and required editorial and technical checks are complete. Distinguish local drafts from published changes.

Update the review spreadsheet as work progresses. Mark reading, integration, preservation, source verification, final prose review, and rendering independently; do not check off a page merely because a script processed it.

## Editing Rules

- Use the five audience entry points in Home. Give workflows, reference details and conceptual explanations one authoritative section, with direct links from other reader paths.
- Keep filenames and titles in existing wiki style.
- Prefer targeted edits over broad rewrites when possible.
- Preserve internal links, image paths, and `_Sidebar.md` consistency.
- Include exact field names and concrete steps for operationally important behavior.
- If a file is necessary to complete the task correctly, work in it even if it was not part of the initially expected file set.
- Do not comment on unrelated local diffs, pre-existing modified files, or surprising worktree state unless they materially conflict with the task or create real risk.
