Welcome to the wiki for MoFaCTs!  This wiki contains the guides for programmers and administrators of MoFaCTs.  Guides for student and instructor usage are found elsewhere.  For information on setting up MoFaCTs for development and individual testing see the [readme](https://github.com/memphis-iis/mofacts-ies/blob/master/README.md).  For information on setting up for production and deployment see the administrators section of this wiki.  For information on the codebase and tooling surrounding mofacts see the programmers section of this wiki.

Please see the sidebar to the right for the wiki menu.

| Roles                  | Function             | Description                                       |
|------------------------|----------------------|---------------------------------------------------|
| All                    | [Content Modules](#Content-Modules)         | All roles can practice with TDFs.                 |
| All                    | [User Profile Edit](#User-Profile-Edit)    | All roles can edit their own user profiles.       |
| Admin, Teacher         | [Content Upload](#Content-Upload)       | Admins and Teachers can upload new content.       |
| Admin, Teacher         | [Data Download](#Data-Download)        | Admins and Teachers can download data.            |
| Admin, Teacher         | [User Admin](#User-Admin)           | Admins and Teachers can manage users.             |
| Admin, Teacher         | [Class Edit](#Class-Edit)           | Admins and Teachers can edit classes.             |
| Admin, Teacher         | [TDF Assignment Edit](#TDF-Assignment-Edit)  | Admins and Teachers can edit TDF assignments.     |
| Admin, Teacher         | [Instructor Reporting](#Instructor-Reporting) | Admins and Teachers can access instructor reports.|
| Admin                  | [Show TDF admin info](#Show-TDF-admin-info)  | Admins can view additional information about TDFs.|
| Admin                  | [Disable selected TDFs](#Disable-selected-TDFs)| Admins can disable certain TDFs.                  |
| Admin                  | [Admin Controls](#Admin-Controls)       | Admins have access to additional administrative controls.|
| Admin                  | [Content Generation](#Content-Generation)   | Admins can generate content.                      |


## <a id="Content-Modules"></a>Content Modules

Content Modules are a key component of the MoFaCTS system. They provide the actual learning and practice experience.

### Overview

Content Modules provide a list of learning materials that the user can practice with. The available materials depend on the user's role and any selections made in the Teacher Select and Class Select sections. The options include:

- Select a content module to practice with.
- Enable or disable audio output for the selected module.
- Enable or disable speech input for the selected module.

### Unit Structure of Learning

Content Modules are organized into units. These units include:

- **Instructions**: These provide guidance on how to navigate and interact with the learning module.
- **Learning Sessions**: These are the main content of the module where users engage with the learning material.
- **Assessment Sessions**: These are evaluations that measure the user's understanding and retention of the learning material.

### Types of Units

Each unit in a Content Module can contain different types of trials or tasks. These include:

- **Multiple Choice**: Users are presented with a question and multiple answer options, and they must select the correct one.
- **Cloze**: Users are presented with a sentence with a missing word or phrase, and they must fill in the blank.
- **Image**: Users are presented with an image and asked a question about it.
- **Sound**: Users are presented with a sound or piece of audio and asked a question about it.
- **Short Answer**: Users are asked a question and must provide a short written answer.

## <a id="User-Profile-Edit"></a>User Profile Edit
### User Edit Functions

Content Modules also include several user edit functions that allow users to customize their learning experience:

- **Impersonation Mode**: If the user is an admin, they can enable impersonation mode. In this mode, nothing will be logged and the user can simulate the experience of other users.
- **Tag Search**: This feature allows users to search for content modules by tag. The tags available depend on the modules that have been uploaded to the system.
- **Content Module Practice**: If the user is an admin or a teacher, they can enable content module practice mode. In this mode, the user can practice with any content module, regardless of whether it is currently assigned to a class.
- **Show Content Module Admin Info**: If the user is an admin, they can enable this feature to view additional information about the content modules, such as the number of times each module has been practiced and the average score.

## <a id="Content-Upload"></a>Content Upload

The "Content Upload" feature in the MoFaCTS system allows users with the roles of 'admin' and 'teacher' to upload various types of files for use in experiments. Here's a more detailed breakdown of the functionality:

- **Upload Stimulus File(s)**: This feature allows users to upload one or more stimulus files. These files are typically used to present stimuli to the students during the experiment. The files can be selected using a file browser and uploaded by clicking the "Upload Stimulus File(s)" button. Once uploaded, these files can be downloaded or deleted.

- **Upload TDF File(s)**: This feature allows users to upload one or more Task Description Files (TDFs). TDFs are used to define the structure and content of an experiment. The files can be selected using a file browser and uploaded by clicking the "Upload TDF File(s)" button. Once uploaded, these files can be downloaded or deleted.

- **Upload Package**: This feature allows users to upload a packaged zip file that contains a combination of TDFs, stimulus files, and other assets. This is useful for uploading multiple related files at once. The package can be selected using a file browser and uploaded by clicking the "Upload Package" button. Once uploaded, these files can be downloaded or deleted.

- **Your Uploaded Files**: This section displays a table of all the files that the user has uploaded. For each file, the table shows the type of the file (TDF, Stim, or other), the name of the file, and options to download or delete the file. Note that deleting a stimulus file will also delete the corresponding TDF and all related history, and this action is not recoverable.

In addition to TDFs and stimulus files, the system also supports the upload of other types of assets. These assets are stored in a MongoDB collection and can be accessed through the `assetLink` helper. The exact types of assets that can be uploaded are not specified in the provided files, but they could include things like images, audio files, or other types of multimedia that might be used in an experiment.

The actual processing of the uploaded files is handled in the `contentUpload.js` file. This includes functions for handling the file upload events, processing the uploaded files, and updating the list of uploaded files. The uploaded files are stored in a MongoDB collection, and the list of uploaded files is updated reactively based on this collection.

## <a id="Data-Download"></a>Data Download

The Data Download function provides several options for downloading data:

1. **Teacher Select**: If the user is an admin, they can select a teacher from a dropdown menu. Once a teacher is selected, they can download all TDF data for the selected teacher.

2. **Class Select**: If a teacher or class is selected, the user can select a class from a dropdown menu. Once a class is selected, they can download all TDF data for the selected class.

3. **Data Downloads**: This section provides a list of data downloads available to the user. The options available depend on the user's role and any selections made in the Teacher Select and Class Select sections. The options include:
    - Download all TDF data for the current user.
    - Download specific TDF data files. The files available depend on the user's role and any selections made in the Teacher Select and Class Select sections.

## <a id="User-Admin"></a>User Admin

The User Administration functionality is a part of the MoFacts system, designed to provide administrative users with the ability to manage users within the system. This functionality is accessible to users who have been assigned either the 'admin' or 'teacher' role.

### Features

The User Administration functionality provides the following features:

1. **Upload User File**: This feature allows administrators to upload a file containing user data. The data in the file is processed and used to update the user information in the system.

2. **Reset Teacher Secret Keys**: This feature allows administrators to reset all teacher secret keys. This can be useful in scenarios where a key has been compromised or lost.

3. **User List**: This feature displays a list of all users in the system. The list can be filtered by a specified string to make it easier to find specific users. For each user in the list, the following information and actions are available:

   - **Username**: The username of the user.
   - **Admin Status**: Indicates whether the user is an admin. Administrators have the option to remove a user from the admin role or add a user to the admin role.
   - **Teacher Status**: Indicates whether the user is a teacher. Administrators have the option to remove a user from the teacher role or add a user to the teacher role.
   - **Impersonate**: This action allows an administrator to impersonate the user. This can be useful for troubleshooting user-specific issues.


## <a id="Class-Edit"></a>Class Edit

The Class Edit Menu functionality is a part of the MoFacts system, specifically designed for users with 'admin' or 'teacher' roles. It provides these users with the ability to manage class-related information within the system.

### Features

The Class Edit Menu functionality provides the following features:

1. **Class Selection**: Teachers and admins can select a class from a dropdown menu. If a class is selected, its details are loaded into the form for editing. If no class is selected, the form is cleared for the creation of a new class.

2. **Class Creation and Editing**: Teachers and admins can create a new class or edit an existing class. The form includes fields for the class name and sections. The class name cannot be blank. Section names are entered as a list, with one section name per line. Blank section names are not allowed.

3. **Class Saving**: Teachers and admins can save the changes they have made to a class. If a new class is being created, it is added to the system. If an existing class is being edited, its details are updated in the system. After a class is saved, a message is displayed to confirm that the class was saved successfully.

4. **Class Sections Update**: The system maintains a list of all class sections associated with the current user. This list is updated whenever a class is saved.

This functionality is designed to make the management of classes and sections straightforward and efficient for teachers and administrators.

## <a id="TDF-Assignment-Edit"></a>TDF Assignment Edit

The TDF Assignment Edit functionality is a part of the MoFacts system, specifically designed for users with 'admin' or 'teacher' roles. It provides these users with the ability to manage TDF (Tutor Description Format) assignments within the system.

### Features

The TDF Assignment Edit functionality provides the following features:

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

## <a id="Show-TDF-admin-info"></a>Show TDF admin info
Shows the owner and source of the uploaded content (for admin use).

## <a id="Disable-selected-TDFs"></a>Disable selected TDFs
Allows administrative deactivation of tdfs that have been shared with others (for admin use).

## <a id="Admin-Controls"></a>Admin Controls

The Admin Control Panel functionality is a part of the MoFacts system, specifically designed for users with 'admin' roles. It provides these users with the ability to manage the verbosity level of the system logs.

### Features

The Admin Control Panel functionality provides the following features:

1. **Log Verbosity Control**: On the Admin Controls page, users can control the verbosity level of the system logs. The verbosity level determines the amount of detail included in the logs. Users can select the verbosity level from the following options:

   - **Server Logs Only**: This option enables logging of server events only.
   - **Function Times Only**: This option enables logging of function execution times only.
   - **Server Logs and Function Times**: This option enables logging of both server events and function execution times.

   Users can select the verbosity level by clicking on the corresponding radio button. The selected verbosity level is saved and applied to the system logs.

2. **Client Log Verbosity Control**: On the Admin Controls page, users can also control the verbosity level of the client-side logs. The options for client-side logs are similar to those for server logs.

## <a id="Content-Generation"></a>Content Generation

The Content Generation functionality is a part of the MoFacts system, specifically designed for users with 'admin' roles. It provides these users with the ability to generate content based on the input text and a specified compression level.

### Features

The Content Generation functionality provides the following features:

1. **Input Text**: Users can input text into a provided text box. The text should be divided into sections by inserting '###' between each section.

2. **Compression Level Selection**: Users can select a compression level between 0.01 and 0.99. The compression level determines the amount of detail included in the generated content.

3. **Email Input**: Users can input an email address where the generated content will be sent.

4. **Content Generation**: Upon clicking the "Generate Content" button, the system begins the content generation process. The input text is split into sections based on the '###' delimiter, and the content generation function is called with the compression level, the sectioned text, and the user's email as parameters. An alert is displayed to inform the user that the content generation process has begun and that an email will be sent to the provided email address with the generated content once it is complete.

This functionality is designed to make the content generation process straightforward and efficient for administrators.

