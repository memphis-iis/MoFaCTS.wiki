# Class Setup and Assignment Workflow

**Last Updated:** 2026-03-10 | **For:** Instructors and administrators

This is the end-to-end operational flow for: create class/section -> upload package -> assign to class -> verify student view -> export data.

## Workflow

1. Create class and section
- Open class management in the admin/teacher interface.
- Create a class and add one or more sections.
- Confirm class and section names are correct before assignment.

2. Upload package
- Upload the `.zip` package containing TDF + stimulus + optional assets.
- Confirm package appears in Content Upload.
- If upload fails, validate zip structure and filenames.

3. Assign package to class
- Select the target class/section.
- Assign the uploaded lesson package.
- Save assignment changes.
- If content uses condition-root structure, confirm the correct root target is assigned.

![Annotated assignment workflow](images/workflows/assign-lesson-annotated.svg)

Annotations:
1. Class/section selector
2. Lesson assignment checklist
3. Save assignment button

4. Verify student view
- Use a student account (or safe impersonation workflow) to verify the lesson appears.
- Confirm sign-in completes and class-selection flow resolves to the expected class.
- Confirm any intended public lesson has `setspec.userselect = "true"`.
- Confirm `Start`/`Continue` behavior and basic trial rendering.
- Verify media/audio if used.

5. Export data
- Open Data Download / Data Output.
- Export expected report type for your class or owner scope.
- Spot-check rows for recent student activity.

## Verification Checklist

- Class and section exist
- Package upload is present and parseable
- Assignment is saved to expected class
- Sign-in and class-select route to expected class context
- Student can see and launch lesson
- Data export contains expected fields and recent attempts

## Fast Failure Triage

If assignment appears correct but students do not see lessons:

1. Re-check class assignment target and section mapping.
2. Re-check whether the lesson should be public, explicitly shared, or class-assigned.
2. Re-check sign-in/class-selection context for that account.
3. Confirm learner account authorization for the selected class.
4. Confirm package references resolve (media/assets present).
5. Validate via Data Output that new activity rows appear after launch attempts.

## See Also

- [Teacher: First Hour](Teacher-First-Hour)
- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Data Output](Data-Output)
- [Admin Features Reference](Admin-Reference)
- [Troubleshooting](Troubleshooting)


