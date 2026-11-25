# Class Setup and Assignment Workflow

Create a class and section, assign a lesson, confirm learner access, and review practice.

## Workflow

### 1. Create a course and sections

- Open **Course Management** in the admin/teacher interface.
- Enter the course name, semester, time zone, and sections. If no section names are supplied, the system creates section `001`.
- Course names must be unique for the same teacher and semester.
- To rename an existing section, edit its name and save the course. Its invitation link and enrollments stay valid. To remove a section and its enrollments, select **Delete** beside that section and save. Enter additional sections in the new-name field.
- Teachers create courses for themselves. Administrators can assign a course to an existing teacher or administrator. If an owner later loses that role, an administrator can transfer the course to another eligible owner.
- Confirm the course and section names before assignment. Use the enrollment link for the intended section; an assignment is not available to an unenrolled learner merely because a link to it exists.

<a id="2-upload-the-package"></a>

### 2. Choose a lesson

Use a lesson you already have access to. If you need to make, import, or upload material, complete the shared authoring workflow first. [Create and test a lesson](Quick-Start-Content-Creation#create-and-test-a-lesson)

### 3. Assign the package to the course

- Select the target class/section.
- Add an individual lesson or follow the [progressive assignment procedure](#progressive-lessons).
- For a condition experiment, confirm the assigned lesson is the intended condition root.
- Save assignment changes.

Progressive practice preserves assignment member order and each member's selected stimulus order. The composed lesson does not apply individual lessons' shuffle or swap settings; those settings still apply when a lesson is practiced individually. Adaptive scheduling can interleave review trials, so this is the base content order, not a requirement to finish one unit before practicing another. Source card identities and practice history remain shared across individual and progressive runs.

If a previously saved progressive run used a shuffled mapping, the compatibility check may reject resume. Launch from Courses to use the current ordered mapping. Preserve the existing trial history.

### Progressive lessons

Learners start and reopen progressive assignments while signed in to their ordinary course account. Passwordless study participants return through the experiment entry.

A progressive lesson is an ordered course assignment containing at least two compatible lessons. Each member must have exactly two units: Unit 1 instructions and Unit 2 a named, unbounded learning session with a valid cluster list and canonical stimulus identities. A lesson can appear only once across a course's individual and progressive assignments.

Use **New progressive lesson**, enter a group name, select an uploaded package and choose **Add package to progression**. The editor adds all eligible lessons in natural lesson-name order. If any lesson is inaccessible, incompatible, or already assigned, the whole package is blocked and the editor shows the reason. Use the member remove and arrow controls to establish the final order. The required, visible-on, and due-on settings apply to the group. Teachers may insert, remove, or reorder members after students begin; saved history is retained, and the next launch uses the latest order.

The selected endpoint supplies the instructions and adaptive-learning settings. See the learner’s guide for how students choose and run the combined session. [Progressive practice](Enrolled-Students#progressive-practice)

If a lesson owner stops sharing a lesson with you, you can keep it in its existing assignment while changing dates, order, or other course settings. You can also remove it. Adding it back, moving it to a different assignment, or changing the assignment type requires access to the lesson again.

An open progressive session retains the ordering revision with which it launched, including after reload. Inserting or reordering members changes later launches. Removing a member prevents further course-context work for that member; removing the endpoint revokes the open session. If a saved prefix includes a removed member, start again from Courses. Existing history remains attached to its original lessons. Older progressive links without a revision also require a fresh launch from Courses.

![Annotated assignment workflow](images/workflows/assign-lesson-annotated.svg)

Annotations:
1. Class/section selector
2. Lesson assignment checklist
3. Save assignment button

### 4. Verify the student view

Verify the experience with an ordinary learner account enrolled in the intended section. Use the class guide for the student’s exact navigation. [Find and complete assignments](Enrolled-Students#find-and-complete-assignments)

- Verify the lesson appears.
- Confirm sign-in completes and the student is enrolled in the expected class/section.
- Confirm any intended public lesson has `setspec.userselect = "true"`.
- Confirm any intended shared lesson was explicitly shared to the target account.
- Confirm `Start`/`Continue` behavior and basic trial rendering.
- Verify media/audio if used.

![Teacher and class selection](images/screenshots/06-class-selection.png)

<a id="5-export-data"></a>

### 5. Review activity

Check the class report after an ordinary learner account records a trial. If you need individual trial rows from a lesson you own, follow the download procedure and spot-check the expected rows. [Download trial data](Data-Output#overview)

## Instructor reporting

1. Open **Instructor Reporting** and select the course and lesson.
2. Review the counts, minutes, and percent correct for each enrolled learner. The report includes qualifying practice on the assigned lesson, including practice completed independently or through another course.
3. Set the practice deadline and check the before- or after-deadline view where applicable. Add or remove an individual deadline exception from the learner’s row.

Deadline exceptions are editable during enrollment. Leaving the course preserves an existing exception, and rejoining allows it to be edited again.

## When an assignment is missing

If assignment appears correct but students do not see lessons:

1. Re-check class assignment target and section mapping.
2. Re-check whether the lesson should be public, explicitly shared, or class-assigned.
3. Re-check student enrollment for the assigned section/course.
4. Confirm package references resolve (media/assets present).
5. After a learner successfully answers a question, confirm the activity appears in the class report. An unsuccessful launch alone does not establish that a trial record should exist.

## See Also

- [Teacher: First Hour](Teacher-First-Hour)
- [Data Output](Data-Output)
- [Troubleshooting](Troubleshooting)
