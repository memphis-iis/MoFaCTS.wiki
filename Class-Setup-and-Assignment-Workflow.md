# Class Setup and Assignment Workflow

**Last Updated:** 2026-10-09 | **For:** Instructors and administrators

This is the end-to-end operational flow for: create class/section -> upload package -> assign to class -> verify student view -> export data.

## Workflow

### 1. Create a course and sections

- Open **Course Management** in the admin/teacher interface.
- Enter the course name, semester, time zone, and sections. If no section names are supplied, the system creates section `001`.
- Course names must be unique for the same teacher and semester.
- To rename an existing section, edit its name and save the course. Its invitation link and enrollments stay valid. To remove a section and its enrollments, select **Delete** beside that section and save. Enter additional sections in the new-name field.
- Teachers create courses for themselves. Administrators can assign a course to an existing teacher or administrator. If an owner later loses that role, an administrator can transfer the course to another eligible owner.
- Confirm the course and section names before assignment. Use the enrollment link for the intended section; an assignment is not available to an unenrolled learner merely because a link to it exists.

### 2. Upload the package

- Upload the `.zip` package containing TDF + stimulus + optional assets.
- Confirm package appears in Content Upload.
- If upload fails, validate zip structure and filenames.

### 3. Assign the package to the course

- Select the target class/section.
- Assign the uploaded lesson package as an individual lesson, or create a progressive lesson, select an uploaded ZIP package, and click **Add package to progression**. Every lesson in that package is added together in natural lesson-name order.
- Use the up/down arrows beside each progressive member to adjust its position; the first Up and last Down arrows are disabled.
- A package containing an inaccessible, incompatible, or already-assigned lesson is blocked as a whole; nothing is partially added.
- Save assignment changes.

Progressive practice preserves assignment member order and each member's selected stimulus order. The composed lesson does not apply individual lessons' shuffle or swap settings; those settings still apply when a lesson is practiced individually. Adaptive scheduling can interleave review trials, so this is the base content order, not a requirement to finish one unit before practicing another. Source card identities and practice history remain shared across individual and progressive runs.

Previously saved progressive runs with shuffled mappings may be rejected by the existing resume compatibility check after this correction. They are not silently remapped, and this change does not delete or modify recorded trial history. Fresh runs use the ordered mapping. Do not clear learner history to bypass a resume compatibility warning.
- If content uses condition-root structure, confirm the correct root target is assigned.

### Progressive lessons

Learners start and reopen progressive assignments while signed in to their ordinary course account. Passwordless study participants return through the experiment entry.

A progressive lesson is an ordered course assignment containing at least two compatible lessons. Each member must have exactly two units: Unit 1 instructions and Unit 2 a named, unbounded learning session with a valid cluster list and canonical stimulus identities. A lesson can appear only once across a course's individual and progressive assignments.

Use **New progressive lesson**, enter a group name, select an uploaded package and choose **Add package to progression**. The editor adds its eligible lessons in package order and reports blocked packages inline. Use the member remove and arrow controls to establish the final order. The required, visible-on, and due-on settings apply to the group. Teachers may insert, remove, or reorder members after students begin; saved history is retained, and the next launch uses the latest order.

Students can always launch each member individually. Starting with member 2, the Courses page also offers a progressive action that combines every member from the beginning through the selected member. The selected endpoint supplies the instructions and adaptive-learning settings. Progressive practice is open-ended: it has no combined completion state, trial limit, or practice-time limit.

If a lesson owner stops sharing a lesson with you, you can keep it in its existing assignment while changing dates, order, or other course settings. You can also remove it. Adding it back, moving it to a different assignment, or changing the assignment type requires access to the lesson again.

An open progressive session retains the ordering revision with which it launched, including after reload. Inserting or reordering members changes later launches. Removing a member prevents further course-context work for that member; removing the endpoint revokes the open session. If a saved prefix includes a removed member, start again from Courses. Existing history remains attached to its original lessons. Older progressive links without a revision also require a fresh launch from Courses.

![Annotated assignment workflow](images/workflows/assign-lesson-annotated.svg)

Annotations:
1. Class/section selector
2. Lesson assignment checklist
3. Save assignment button

### 4. Verify the student view

Public courses are discoverable to signed-in learners. Learners use **Join** on the Courses page and select a section when several are available. They must join before launching course assignments. Private courses remain visible to enrolled learners, the owner, and administrators; a learner can also join through a direct invitation to their section. Once the section membership is saved, the learner can continue even if the confirmation email cannot be sent. The enrollment screen lists only instructors with a public section or a section the learner already belongs to in the current semester. It shows each instructor's current display label, which can be an email address. Owner/admin access is not evidence that an ordinary learner can launch the assignment.

An instructor can add, change, or remove an individual deadline exception while the student is enrolled in the course. Leaving the course preserves the exception, and rejoining allows it to be edited again.

- Use a student account (or safe impersonation workflow) to verify the lesson appears.
- Confirm sign-in completes and the student is enrolled in the expected class/section.
- Confirm any intended public lesson has `setspec.userselect = "true"`.
- Confirm any intended shared lesson was explicitly shared to the target account.
- Confirm `Start`/`Continue` behavior and basic trial rendering.
- Verify media/audio if used.

![Teacher and class selection](images/screenshots/06-class-selection.png)

### 5. Export data

- Open Data Download / Data Output.
- Export expected owner-scoped report.
- Spot-check rows for recent student activity.

## Verification Checklist

- Class and section exist
- Package upload is present and parseable
- Assignment is saved to expected class
- Progressive members are eligible, unique within the course, and in the intended order
- Sign-in and class-select route to expected class context
- Student can see and launch lesson
- Data export contains expected fields and recent attempts

## Fast Failure Triage

If assignment appears correct but students do not see lessons:

1. Re-check class assignment target and section mapping.
2. Re-check whether the lesson should be public, explicitly shared, or class-assigned.
3. Re-check student enrollment for the assigned section/course.
4. Confirm package references resolve (media/assets present).
5. Validate via Data Output that new activity rows appear after launch attempts.

## See Also

- [Teacher: First Hour](Teacher-First-Hour)
- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Data Output](Data-Output)
- [Admin Features Reference](Admin-Reference)
- [Troubleshooting](Troubleshooting)


