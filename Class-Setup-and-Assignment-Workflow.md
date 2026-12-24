# Class Setup and Assignment Workflow

Create a class and section, assign a lesson, confirm learner access, and review practice.

## Workflow

### 1. Create a course and sections

- Open **Course Management** in the admin/teacher interface.
- Enter the course name, time zone, availability dates, visibility, and one section name per line. Use a distinct course name for each class you teach. MoFaCTS ignores capitalization when checking names. You can keep the original name when editing an older class that shares its name with another term. If you leave section names blank on creation, MoFaCTS creates section `001`.
- Courses start private. Use section links for private enrollment. Choose **Public** when you want the course to appear under **Unenrolled courses** during its availability window.
- To rename an existing section, edit its name and choose **Save course**. Its link and enrollments stay valid. To remove a section and its enrollments, select **Delete** beside it and save. Enter new section names under **Additional sections**. Keep at least one distinctly named section.
- Leave either course date blank to keep that end of the availability window open. To remove a saved start or end date, clear that field and save. Enter replacement dates in the course time zone.
- The editor creates a course for the signed-in teacher or administrator. Contact the site administrator about changing course ownership. If the owner changes, send learners the current section link.

#### Invite learners

1. Copy the appropriate link from **Section links** in **Course Management** and send it to that section. Use the current link after transferring a course to a different owner.
2. Ask learners to sign in with their own accounts and open the link. The link enrolls the signed-in account in that section. Share a private course link only with the intended learners.
3. Have learners check **My courses** for the correct class. Account creation or CSV user import leaves section enrollment as a separate step. [Learner enrollment](Enrolled-Students#access-your-class)

Deleting a course removes its sections, invitations, enrollments, and assignment rows. Learner history is retained.

<a id="2-upload-the-package"></a>

### 2. Choose a lesson

Choose a lesson you own or that its owner explicitly shared with you. Public practice visibility alone does not add the lesson to a teacher's assignment picker. If you need to make, import, or upload material, complete the shared authoring workflow first. [Create and test a lesson](Quick-Start-Content-Creation#create-and-test-a-lesson) · [Share a lesson](Quick-Start-Content-Creation#share-a-lesson)

### 3. Assign the package to the course

- In **Assignments**, select the course. Assignments apply to the course's enrolled sections.
- Under **Add lesson**, search for the lesson and select its row to add it. Use **Selected assignments** to choose its dates, order, and **Required** label. The course supports up to 250 assignment rows. One progressive group uses one row. To combine multiple lessons, follow [Progressive lessons](#progressive-lessons).
- For a condition experiment, confirm the assigned lesson is the intended condition root.
- Choose **Save Assignments** and check the saved list. If the save conflicts with a more recent edit, reload and compare the saved list with the intended changes before retrying.

Set **Visible on** and **Due on** in the course time zone. If you set both, choose a due date at or after the opening date. Use the [learner dates and availability guide](Enrolled-Students#find-and-complete-assignments) to check what students see, and [Instructor Reporting](#instructor-reporting) to interpret deadline totals.

### Change an assignment after learners begin

You can change dates and order on the current assignment. If a lesson owner removes your share, you can still keep the lesson in the same assignment or remove it. Adding it back, moving it to another assignment, or changing the assignment type requires access to the lesson again.

Removing a lesson ends the access granted by that assignment. Learners keep their practice history, and reassignment can restore access to it. A public lesson, direct share, or another active assignment can give learners an independent way to practice. Changing the display dates and removing the assignment serve different purposes.

### Progressive lessons

Learners start and reopen progressive assignments while signed in to their ordinary course account. Passwordless study participants return through the experiment entry.

A progressive lesson is an ordered course assignment containing at least two compatible lessons. Each member must have exactly two units: Unit 1 instructions and Unit 2 a named, unbounded learning session with a valid cluster list and canonical stimulus identities. A lesson can appear only once across a course's individual and progressive assignments.

Use **New progressive lesson**, enter a group name, select an uploaded package and choose **Add package to progression**. The editor adds all eligible lessons in natural lesson-name order. If any lesson is inaccessible, incompatible, or already assigned, the whole package is blocked and the editor shows the reason. Use the member remove and arrow controls to establish the final order. The required, visible-on, and due-on settings apply to the group. Teachers may insert, remove, or reorder members after students begin; saved history is retained, and the next launch uses the latest order.

The selected endpoint supplies the instructions and adaptive-learning settings. See the learner’s guide for how students choose and run the combined session. [Progressive practice](Enrolled-Students#progressive-practice)

The composed lesson preserves each member's selected stimulus order and shared card identity. Individual lessons' shuffle and swap settings apply when you run those lessons separately. Adaptive scheduling can interleave review trials across all included members.

An open progressive session retains the ordering revision with which it launched, including after reload. Inserting or reordering members changes later launches. Removing a member prevents further course-context work for that member. Removing the endpoint revokes the open session. If a saved prefix includes a removed member, or an older run cannot restore its mapping or ordering revision, start again from **Courses**. History remains attached to its original lessons.

![Assignment workflow showing the course selector, lesson picker and selected assignments, and the Save assignments action](images/workflows/assign-lesson-annotated.svg)

### 4. Verify the student view

Verify the experience with an ordinary learner account enrolled in the intended section. Use the class guide for the student’s exact navigation. [Find and complete assignments](Enrolled-Students#find-and-complete-assignments)

- Verify the lesson appears.
- Confirm sign-in completes and the student is enrolled in the expected class/section.
- Confirm the assignment opens from **Courses** under the correct learner account. A learner who only has access through the course will find the lesson there. **Practice** also lists lessons the learner owns, lessons shared directly with them, and public lessons. [Check lesson access](Quick-Start-Content-Creation#lesson-access-and-ownership)
- As the course owner, you can preview a lesson before it opens to students. Administrators can do the same. To check student access, use an enrolled learner account during the course window after the assignment opens.
- Confirm `Start`/`Continue` behavior and basic trial rendering.
- Verify media/audio if used.

<a id="5-export-data"></a>

### 5. Review activity

Check the class report after an enrolled learner records a trial. For individual trial rows from a lesson you own, use [Data Download](Data-Output#choose-what-to-download).

## Instructor reporting

Open **Instructor Reporting**, select the course, and choose the assigned lesson under **Select a module**. The report includes practice by currently enrolled learners, even when they started the lesson independently or through another course. When you assign a root lesson with multiple conditions, its report combines practice on the root and all its declared conditions. For a progressive group, select each member separately. Learners appear once they have a practice trial or recorded active learning time.

The report uses the same practice measures as the Practice Dashboard.

- **Count** includes study trials and response attempts. Instruction views, worksheet reviews, and intermediate scoring steps do not add trials.
- **Percent correct** divides correct answers by all answers scored correct or incorrect. **N/A** means there are no scored answers. The class percentage uses all scored answers across learners.
- **Total time (min)** includes trial and feedback time for ordinary practice and recorded active learning time for SPARC. A dash means timing is incomplete.

For example, 10 study trials, 8 correct answers, and 2 incorrect answers give a count of 20 and a score of 80%.

### Review deadlines and exceptions

Set the assignment deadline in **Assignments**. **Instructor Reporting** shows one row per learner with all eligible attempts. Select **Group attempts by cutoff** to see attempts before the displayed deadline and attempts at or after it. The report uses the saved time and shows it in the course time zone. If there is no assignment deadline, an older lesson-level due date can supply the cutoff. A date-only value in that older setting means midnight UTC.

Enter a **Custom report cutoff** to compare attempts against another date and time in the course time zone. Clear the field to use the saved deadline again. This control changes only the report. Totals include every eligible attempt in either view.

With the deadline groups visible, enter an **Exception date** and time and choose **Add exception** from the learner's row at or after the cutoff. Use **Remove exception** on an existing one. The action requires current enrollment and can extend the reporting window for that learner, including all members of a progressive assignment. The assignment's **Due on** date still governs the learner's overdue status. A change in section membership preserves an existing exception.

To compare individual conditions or examine specific trials, use the [lesson-owner downloads](Data-Output#choose-what-to-download).

## When an assignment is missing

If assignment appears correct but students do not see lessons:

1. Open the intended course in **Assignments** and check the saved list, course dates, and **Visible on** date.
2. Confirm the learner signed into the correct site and joined the intended section. Send the current section link if they joined the wrong one.
3. If the row appears but fails to open, test the lesson as the intended learner and check its stimulus and media references. Confirm the resulting record in the report for the lesson that recorded it.

## See Also

- [Teacher: First Hour](Teacher-First-Hour)
- [Data Output](Data-Output)
- [Troubleshooting](Troubleshooting)
