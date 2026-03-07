# Tutorial: Update a Live Lesson Safely

**Last Updated:** 2026-03-04 | **For:** Teachers and administrators | **Level:** Advanced

## Goal

Apply lesson changes without breaking in-progress learners or reporting continuity.

## Safe-change policy

1. Prefer creating a new lesson version for major structural changes.
2. Keep existing lesson for active cohorts unless change is urgent/fix-critical.
3. Communicate change windows to instructors and support staff.

## Recommended workflow

1. Clone current TDF package and increment lesson/version label.
2. Apply edits in a staging package.
3. Validate with test student accounts.
4. Upload as new package.
5. Assign new version to future cohorts/sections.
6. Keep currently assigned lesson packages for active in-progress users when needed.

## High-risk changes

- Reindexing cluster order in active assessment schedules
- Removing units already referenced by in-progress students
- Changing scoring/timing behavior mid-cohort without notice
- Changing media references without validating canonical asset resolution

## Rollback plan

- Keep previous package available
- Preserve assignment snapshot before switching
- If regression appears, reassign prior version and document incident

## Validation checklist before switch

1. Validate lesson launch for one real student account.
2. Validate media (audio/image/video) references resolve in assigned package scope.
3. Validate one post-update attempt appears in Data Output.
4. If condition-root assignments are in use, validate expected condition labels still appear.

## See Also

- [Content Creation Reference Tables](Content-Creation-Reference-Tables)
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow)
- [Admin Reference](Admin-Reference)
- [Data Output](Data-Output)
- [Troubleshooting](Troubleshooting)

