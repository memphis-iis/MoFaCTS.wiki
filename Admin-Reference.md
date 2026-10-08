# Admin Features Reference

**Last Updated:** 2026-05-23 | **For:** Administrators, Teachers, Content Owners | **Level:** Advanced

## Start Here

1. Deploy or verify production: [Remote Install](Remote-Install)
2. Confirm runtime configuration: [Settings.json Reference](Settings-json-Reference)

### Recoverable system warnings

Open **Admin Tests → Recoverable system warnings** to inspect minor recoverable events reported by the application. The log shows the newest 50 records; use **Older warnings** for earlier pages and **Refresh** to return to the newest records. Only administrators can read it.

AutoTutor citation mismatches (wrong conversation references or quotation text) are recorded here while the learner continues with the AI's unchanged score. Each event includes its time, lesson reference when available, and mismatch count. Student answers and quotations are not copied into this log. Events are client-reported diagnostics, not independently verified scoring findings. Diagnostic delivery is best effort and cannot stop the learner's session.

The log begins collecting after the updated application is deployed; it does not reconstruct earlier events.

---

##  Overview

This page provides a comprehensive reference for all administrative and teaching features available in MoFaCTS once the application is installed and running.

>  **Quick Navigation:** Use the function table below to jump to specific features, or browse the sidebar for other documentation.

---

| Roles                  | Function             | Description                                       |
|------------------------|----------------------|---------------------------------------------------|
| All                    | [User Roles & Permissions](#User-Roles) | Understanding MoFaCTS role system and permissions. |
| All                    | [Lessons](#Lessons)         | All roles can practice with TDFs.                 |
| All authenticated users | [Content Upload](#Content-Upload)       | Users can access lessons they own or that were explicitly shared with them. |
| All authenticated users | [Data Download](#Data-Download)        | Users can download all learner data for TDFs they own. |
| Admin, Teacher         | [User Admin](#User-Admin)           | Admins and Teachers can manage users.             |
| Admin, Teacher         | [Class Edit](#Class-Edit)           | Admins and Teachers can edit classes.             |
| Admin, Teacher         | [TDF Assignment Edit](#TDF-Assignment-Edit)  | Admins and Teachers can edit TDF assignments.     |
| Admin, Teacher         | [Instructor Reporting](#Instructor-Reporting) | Admins and Teachers can access instructor reports.|
| Admin                  | [Show TDF admin info](#Admin-Controls)  | Admins can view additional information about TDFs.|
| Admin                  | [Disable selected TDFs](#Admin-Controls)| Admins can disable certain TDFs.                  |
| Admin                  | [Admin Controls](#Admin-Controls)       | Admins have access to additional administrative controls.|
| Admin                  | [Content Generation](#Content-Generation)   | Admins can generate content.                      |

---

## <a id="User-Roles"></a>User Roles & Permissions

### Overview

MoFaCTS uses the `alanning:roles` package to implement role-based access control. See the [official documentation](https://github.com/alanning/meteor-roles/) for technical details.

### Role Assignment

On server startup, MoFaCTS reads role assignments from the site configuration file (`server/lib/siteConfig.ts`). The system adds any usernames (or email addresses) found in the configuration arrays to the corresponding roles.

**Important notes:**
- Role assignment logic will NOT remove users from roles on startup - only add them
- Server-side methods handle actual security enforcement
- Client-side role checks are for UI convenience only (not security)
- See `mofacts/server/methods/` for server-side security implementation details

### Available Roles

MoFaCTS has three primary roles:

1. **Admin** - Full system access
   - All teacher capabilities
   - User management (add/remove roles)
   - System configuration (theming, admin controls)
   - TDF management (disable TDFs, view admin info)
   - Content generation tools

2. **Teacher** - Content management and student oversight
   - Upload and manage content (TDFs, packages)
   - Create and manage classes
   - Assign TDFs to students
   - Download student performance data
   - Access instructor reporting

3. **Student** - Learning and practice
   - Access assigned lessons
   - Access public lessons marked with `setspec.userselect = "true"`
   - Access lessons explicitly shared through content accessors
   - Practice with TDFs
   - View personal progress
   - (Default role for all authenticated users)

See the [function table](#overview) above for detailed role-based feature access.

Users who try to open a role-restricted page without the required role see an access-denied page instead of the protected tool:

![Access denied page](images/screenshots/15-access-denied.png)

---

## <a id="Lessons"></a>Lessons

Lessons are a key component of the MoFaCTS system.

### Overview

Lessons provide the list of learning materials a user can practice with. The learner dashboard now follows one visibility rule for every authenticated user:

- lessons the current user owns
- lessons marked public with `content.tdfs.tutor.setspec.userselect = "true"`
- lessons explicitly shared with the current user through content accessors
- class-assigned lessons for a valid enrolled class/course assignment

Class assignment adds to the visible set; it does not replace owned/shared/public lessons. From that dashboard a user can:

- Select a lesson to practice with.
- Enable or disable audio output for the selected lesson.
- Enable or disable speech input for the selected lesson.
- Tag search for lessons by tag. The tags available depend on the lessons that have been uploaded to the system.

### Unit Structure of Learning

Lessons are organized into units. These units include:

- **Instructions**: These provide guidance on how to navigate and interact with the lesson.
- **Learning Sessions**: These are the main content of the module where users engage with the learning material.
- **Assessment Sessions**: These are evaluations that measure the user's understanding and retention of the learning material.

### Types of Units

Each unit in a lesson can contain different types of trials or tasks. These include:

- **Multiple Choice**: Users are presented with a question and multiple answer options, and they must select the correct one.
- **Cloze**: Users are presented with a sentence with a missing word or phrase, and they must fill in the blank.
- **Image**: Users are presented with an image and asked a question about it.
- **Sound**: Users are presented with a sound or piece of audio and asked a question about it.
- **Short Answer**: Users are asked a question and must provide a short written answer.

Lessons also include several functions for admins:

- **Impersonation Mode**: If the user is an admin, they can enable impersonation mode. In this mode, nothing will be logged and the user can simulate the experience of other users.
- **Show Lesson Admin Info**: If the user is an admin, they can enable this feature to view additional information about lessons, such as practice counts and average scores.
- **Disable selected TDFs**: Allows administrative deactivation of tdfs that have been shared with others (for admin use).

## <a id="Content-Upload"></a>Content Upload

Content Upload is a content-access workspace, not a role-override workspace.

![Content Manager page](images/screenshots/07-content-upload.png)

- Any authenticated user can open Content Upload.
- The list shows lessons the current user owns and lessons explicitly shared with the current user through content accessors.
- Admins do not bypass this rule.
- Public learner access alone does not make a lesson appear here.

Main functions:

- **Assets / lesson list**: Shows root TDFs the current user owns or that were explicitly shared with the current user. Root TDFs control multiple randomized conditions called sub-TDFs. Content Upload displays the root TDF and summarizes its condition branches.
- **Upload Package**: Select or drag one or more packaged zip files containing TDFs, stimulus files, and optional assets. Multiple packages are queued and processed one at a time. Uploaded content is owned by the current user account. MoFaCTS automatically assigns stable TDF IDs: ID-less packages create new lessons regardless of filename, while an ID-bearing package requires one package-level confirmation before updating content the uploader can manage. Current-package downloads include these IDs automatically. The content list hides generated TDF record IDs; this does not remove package identity or condition references. Authored SPARC page, node, and rule identifiers remain editable because content can reference them.
- **Public toggle**: Public learner visibility is controlled by `content.tdfs.tutor.setspec.userselect`. When this value is `"true"`, the lesson appears on learner dashboards for authenticated users.
- **Accessor management**: Owners can explicitly share content without transferring ownership. Shared users can access that content in Content Upload, but ownership controls remain owner-only.

## <a id="Data-Download"></a>Data Download

Data Download is owner-scoped export, not role-scoped reporting.

![Data Download page](images/screenshots/09-data-download.png)

1. The page is available to any authenticated user.
2. The list only shows TDFs owned by the current user.
3. Exports include all learner data collected for those owned TDFs.
4. Admins do not bypass ownership rules here.
5. Shared/accessor access is not enough to export another owner's TDF data from this flow.

Current page behavior:
- **Download all owned TDF data**: Export all learner data for every TDF owned by the current user.
- **Download specific TDF data**: Export all learner data for one selected owned TDF.
- **Condition-root export scope**: Root-based export includes the selected owned root plus any owned condition children resolved from that root.
- **No teacher/class scope selector**: This flow no longer supports selecting another teacher or a class for export.

## <a id="User-Admin"></a>User Admin

The User Administration functionality is a part of MoFaCTS, designed to provide administrative users with the ability to manage users within the system. This functionality is accessible to users who have been assigned either the 'admin' or 'teacher' role. The User Administration functionality provides the following features:

1. **Upload User File**: This feature allows administrators to upload a file containing user data. The data in the file is processed and used to update the user information in the system.

2. **Reset Teacher Secret Keys**: This feature allows administrators to reset all teacher secret keys. This can be useful in scenarios where a key has been compromised or lost.

3. **User List**: This feature displays a list of every user in the system. The list can be filtered by a specified string to make it easier to find specific users. For each user in the list, the following information and actions are available:

   - **Username**: The username of the user.
   - **Admin Status**: Indicates whether the user is an admin. Administrators have the option to remove a user from the admin role or add a user to the admin role.
   - **Teacher Status**: Indicates whether the user is a teacher. Administrators have the option to remove a user from the teacher role or add a user to the teacher role.
   - **Impersonate**: This action allows an administrator to impersonate the user. This can be useful for troubleshooting user-specific issues.


## <a id="Class-Edit"></a>Class Edit

The Class Edit Menu functionality is a part of MoFaCTS, specifically designed for users with 'admin' or 'teacher' roles. It provides these users with the ability to manage class-related information within the system. The Class Edit Menu functionality provides the following features:

1. **Class Selection**: Teachers and admins can select a class from a dropdown menu. If a class is selected, its details are loaded into the form for editing. If no class is selected, the form is cleared for the creation of a new class.

2. **Class Creation and Editing**: Teachers and admins can create a new class or edit an existing class. The form includes fields for the class name and sections. The class name cannot be blank. Section names are entered as a list, with one section name per line. Blank section names are not allowed.

3. **Class Saving**: Teachers and admins can save the changes they have made to a class. If a new class is being created, it is added to the system. If an existing class is being edited, its details are updated in the system. After a class is saved, a message is displayed to confirm that the class was saved successfully.

4. **Class Sections Update**: The system maintains a list of all class sections associated with the current user. This list is updated whenever a class is saved.

This functionality is designed to make the management of classes and sections straightforward and efficient for teachers and administrators.

## <a id="TDF-Assignment-Edit"></a>TDF Assignment Edit

The TDF Assignment Edit functionality is a part of MoFaCTS, specifically designed for users with 'admin' or 'teacher' roles. It provides these users with the ability to manage Tutor Definition File (TDF) assignments within the system. The TDF Assignment Edit functionality provides the following features:

1. **Class Selection**: Teachers and admins can select a class from a dropdown menu. The TDF assignments for the selected class are loaded for editing.

2. **TDF Assignment Editing**: Teachers and admins can edit the TDF assignments for the selected class. They can select TDFs to be assigned to the class from a list of all available TDFs. They can also unselect TDFs that are currently assigned to the class.

3. **TDF Assignment Saving**: Teachers and admins can save the changes they have made to the TDF assignments for the class. The updated TDF assignments are saved to the system.

## <a id="Instructor-Reporting"></a>Instructor Reporting

The Instructor Reporting function provides a detailed report of student performance for instructors:

1. **Class Selection**: If the user is an admin or a teacher, they can select a class from a dropdown menu. Once a class is selected, a report is generated for the selected class.

2. **Select Chapter**: If a class is selected, the user can select a chapter from a dropdown menu. Once a chapter is selected, a report is generated for the selected chapter.

3. **Practice Deadline**: If a chapter is selected, the user can set a practice deadline. The report will then be generated based on this deadline.

4. **Filter By Due Date**: If a chapter has a due date set, the user can enable a filter to separate the report into two sections: one for students who completed before the due date and one for students who completed after the due date. The user can also set an exception date.

5. **Class Data**: This section displays a table of student performance data. For each student, the table shows the student's username, percent correct, count, total time in minutes, and any exceptions. The user can also add or remove exceptions for each student.


## <a id="Admin-Controls"></a>Admin Controls

The Admin Control Panel is available to users with the `admin` role. It provides server status information, a display-cache maintenance action, and persisted logging controls.

1. **Server Status**: Shows server storage utilization.
2. **Server Logging**: Controls MoFaCTS `serverConsole` output across server processes.
   - **Off**: Suppresses `serverConsole` output.
   - **Routine Server Logs**: Shows normal operational diagnostics. This is the default.
   - **Detailed Server Logs**: Includes routine diagnostics and level-2 trace messages.
3. **Browser Console Logging**: Controls MoFaCTS `clientConsole` output in authenticated browsers.
   - **Off**: Suppresses `clientConsole` output.
   - **Important Diagnostics**: Shows level-1 diagnostics.
   - **Detailed Trace**: Shows level-1 and level-2 diagnostics.
4. **Display Cache Maintenance**: Rebuilds the stimulus display-type cache.

Logging selections are saved immediately. While a save is pending, that radio group is disabled and displays inline status. A successful save displays confirmation; a failed save restores the previous selection and displays the error.

## <a id="Content-Generation"></a>Content Generation

The Content Generation functionality is a part of MoFaCTS, specifically designed for users with 'admin' roles. It provides these users with the ability to generate content based on the input text and a specified compression level. The Content Generation functionality provides the following features:

1. **Input Text**: Users can input text into a provided text box. The text should be divided into sections by inserting '###' between each section.

2. **Compression Level Selection**: Users can select a compression level between 0.01 and 0.99. The compression level determines the amount of detail included in the generated content.

3. **Email Input**: Users can input an email address where the generated content will be sent.

4. **Content Generation**: Upon clicking the "Generate Content" button, the system begins the content generation process. The input text is split into sections based on the '###' delimiter, and the content generation function is called with the compression level, the sectioned text, and the user's email as parameters. An alert is displayed to inform the user that the content generation process has begun and that an email will be sent to the provided email address with the generated content once it is complete.

This functionality is designed to make the content generation process straightforward and efficient for administrators.

## Prolific researcher panel

Teachers and administrators use **Prolific** in the sidebar (`/prolific`). Each researcher connects their own API token, selects a workspace/project and existing study, and links it to their own MoFaCTS experiment with reminder text. Tokens are encrypted server-side using the deployment's existing encryption key and are never published. The study ID and root `prolificCompletionUrl` must already be configured in the experiment. Linked identities cannot be reassigned to another account or lesson.

The panel provides study/participant progress, individual or selected-group approvals, manually entered bonuses with currency and fee/tax previews, individual or selected-group messages, and lockout-expiry reminders. Study creation/publishing, rejection, local participant removal, and longitudinal wave management stay outside MoFaCTS. These are new participation records; no old accounts, credentials, histories, or Turk messages are migrated.

The initial Prolific submission is completed after the first saved session, not after all return visits. A session ends at a positive lockout after completed work, or at the end of the entire assigned lesson. Later visits use the private return links included in Prolific reminder messages and researcher-entered bonuses. Return links do not bypass lockouts. Ordinary experiment participants retain their existing entry and navigation.

Confirm each approval, message batch, or bonus preview explicitly. Bonus `accepted` means Prolific accepted the request, not that payment settled. Prolific's bonus payment endpoint is not idempotent; MoFaCTS durably claims each operation before sending and never repeats a claimed request. `review-required` indicates an uncertain result and blocks conflicting operations. Verify the result on Prolific and record an external review before deciding whether to prepare another operation. A recorded review is the researcher's assertion, not a provider receipt. Submitted operations retain their per-recipient outcomes for partial batches.

Reminders are queued once per saved lockout and processed in batches of up to 20 each minute. Completed/superseded sessions cancel pending reminders. Only definitively failed reminders offer an explicit retry. An uncertain send stays visible for review and is never automatically resent. Prolific controls email notifications for its messages. Ordinary experiment lockout/countdown/Continue behavior remains unchanged.

Study and participant views show 20 rows per page. The panel shows the most recent 50 operations/reminders and 100 returned messages for the selected study, including explicitly labeled messages with no study specified; use Prolific for its full history. Authorized history exports append participant, study, and submission identity columns, leaving ordinary participants blank. Do not share participant return links or export data publicly.

For setup, validation, and test commands, see the application repository's [authoring guide](https://github.com/memphis-iis/mofacts/blob/main/docs/authoring.md#prolific-participation-and-researcher-controls) and [Prolific API documentation](https://docs.prolific.com/api-reference).

## Retired Mechanical Turk integration

Mechanical Turk operations and their management page have been removed. MoFaCTS no longer creates Turk credential profiles, sends Turk messages, schedules reminders, or issues bonuses. Existing stored profiles and message records are not migrated or deleted. The old `mturkSandbox` setting is unused.

Old `turkemail`, `turkemailsubject`, and `turkbonus` unit and unit-template fields are accepted silently with any JSON value, hidden from authoring controls, and preserved during saves. They have no effect. Ordinary experiment login, lockout timing, Continue navigation, and existing Prolific entry remain available. The default login label is the localized Participant ID text; authored overrides still apply.


---

## See Also

- [Settings.json Reference](Settings-json-Reference) - Runtime configuration
- [Custom Help Page Setup](Custom-Help-Page-Setup) - In-app help
- [Data Output](Data-Output) - Student data downloads
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow) - Assignment workflow
- [Troubleshooting](Troubleshooting) - Issue triage



