# MoFaCTS Wiki Agent Notes

Use this file as the operating guide for automation and documentation edits in this wiki repository.

## Scope
- Repository: `C:\Users\ppavl\OneDrive\Active projects\mofacts.wiki`
- Edit only wiki docs/assets in this repo.
- Do not edit application code from this repo.

## Source of truth
- Treat app behavior in `mofacts/svelte-app` and active config semantics as authoritative.
- Document current behavior only.
- Do not include old-vs-new comparisons, migration-era framing, or version-history narratives.
- If wiki text conflicts with current behavior, update the wiki to match behavior.

## Editing rules
- Keep page titles and filenames in existing wiki style (hyphenated markdown names).
- Prefer small, targeted edits over broad rewrites.
- Remove obsolete or duplicate guidance instead of keeping parallel old/new instructions.
- If a page exists only to compare old and new behavior, remove or rewrite it into current-state guidance.
- Preserve links, image paths, and `_Sidebar.md` navigation consistency.
- Add concrete steps, exact field names, and examples when behavior is operationally important.

## Quality bar
- Be explicit about user-visible behavior, configuration impact, and prerequisites.
- Avoid speculative statements; verify against code/config or mark as TODO with owner/context.
- Keep language concise and actionable for teachers, researchers, and developers.

## PR/checklist for wiki edits
- Confirm changed pages render as valid markdown.
- Confirm internal links and image references still resolve.
- Confirm no remaining contradictory guidance in nearby pages.
