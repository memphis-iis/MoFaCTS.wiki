# Content Creation Concepts

**Last Updated:** 2026-02-15 | **For:** Teachers & Content Creators | **Level:** Intermediate

This page defines authoring terms and boundaries. For field-level lookup, use [Content Creation Reference Tables](Content-Creation-Reference-Tables). For practical templates, use [Content Creation Cookbook](Content-Creation-Cookbook).

## Core Objects

- **TDF (Tutor Definition File):** controls lesson/session structure and behavior.
- **Stimulus file:** contains question/answer/media rows referenced by the TDF.
- **TDF package:** uploadable bundle that typically includes one or more TDFs plus stimuli/assets.
- **Unit:** one lesson segment (instruction, learning session, assessment session, or video flow).
- **Trial type:** per-item behavior mode (for example `d`, `t`, `s`, `m`, `n`, `i`, `f`).

## Authoring Boundaries

### `deliveryparams` vs `uiSettings`

- Use `deliveryparams` for behavior/timing/scoring (what happens and when).
- Use `uiSettings` for presentation and text/visibility (how it looks).
- If a change impacts correctness/scheduling, it is not purely UI.

### `setspec` vs `unit`

- `setspec` is lesson-wide default and identity (applies to all units).
- `unit` defines per-section behavior and can override relevant settings.

### UI vs TDF

- TDF is the source of truth for trial behavior.
- Admin/teacher UI assigns uploaded packages to classes; it does not redefine trial logic.
- When behavior is wrong, fix and re-upload the TDF package.

## Content Lifecycle

1. Draft/validate TDF + stimulus data.
2. Package and upload.
3. Assign to class/section.
4. Verify learner-facing behavior.
5. Iterate with logs/troubleshooting data.

## See Also

- [Content Creation and Posting (hub)](Content-Creation-and-Posting)
- [Content Creation Reference Tables](Content-Creation-Reference-Tables)
- [Content Creation Cookbook](Content-Creation-Cookbook)
- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Trial Types Reference](Trial-Types-Reference)
- [Glossary](Glossary)
