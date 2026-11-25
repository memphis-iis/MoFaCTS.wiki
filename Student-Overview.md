# General Students

<a id="what-is-the-mofacts-system"></a>

MoFaCTS helps you practice and review lessons and track your progress. Start here for everyday practice. For coursework, use the class guide. [Enrolled Students](Enrolled-Students)

## Sign In

![MoFaCTS sign-in screen](images/screenshots/01-sign-in.png)

Open the sign-in page for your MoFaCTS site. If your teacher gave you a class or section link, follow the class guide after signing in. [Access your class](Enrolled-Students#access-your-class)

### How do I create an account?

Use the sign-up link on the sign-in page when your MoFaCTS site allows public account creation. Some deployments create accounts through instructors, administrators, or experiment links instead.

Submit the sign-up form by choosing **Create account** or pressing **Enter** in a form field.

![MoFaCTS sign-up screen](images/screenshots/02-sign-up.png)

### What if I forget my password?

Use **Forgot password?** from the sign-in page. Enter the email address for your account and follow the reset link sent by the system.

![MoFaCTS password reset screen](images/screenshots/03-password-reset.png)

## Learning Dashboard

![Learning dashboard](images/screenshots/05-learning-dashboard.png)

The Learning Dashboard is your home base for all practice activities. When you open it, you'll see a search bar at the top where you can find lessons quickly by name or tag, and below that, a table listing all your available lessons. Your search is remembered for your account in the current browser. Use the clear-search button to show the full list again if lessons seem to be missing.

Your dashboard can include lessons from several sources at the same time:
- lessons you own
- lessons your account has been explicitly shared on
- lessons made public by their owner
- lessons assigned to you through a valid class/course assignment

For each lesson, the dashboard shows how many questions you've answered (Total Trials), your correctness percentage across all attempts (Overall Accuracy), and your performance on the most recent 10 trials (Last 10 Accuracy). You can also see how many minutes you've spent practicing, how many different concepts you've encountered (Items Practiced), how many separate days you've practiced, and when you last worked on the lesson. Small icons indicate whether text-to-speech (headphones icon) or speech recognition (microphone icon) features are available for that lesson.

Recently practiced lessons appear first.

The headphones indicator appears for lessons authored with spoken prompts or feedback. Its active state also depends on your effective audio mode and an available provider key. Read its label to distinguish audio turned off from missing configuration.

On narrow screens, the dashboard changes from a table into stacked lesson cards:

![Learning dashboard on mobile](images/screenshots/12-learning-dashboard-mobile.png)

<a id="courses-and-progressive-practice"></a>

For course assignments and progressive practice, see [Enrolled Students](Enrolled-Students#find-and-complete-assignments).

## Start, save, and resume a lesson

Choose **Start** to open a lesson and **Continue** to resume saved work. Practice usually shows feedback after an answer. Assessments and timed worksheets can delay or omit it. Submitted work saves automatically. If a lesson changed and your saved progress cannot be resumed, ask the lesson owner or site support.

Use **Save and return to practice menu** to leave a lesson. If your answer is still being checked or feedback is showing, the button displays **Saving...** while the answered trial finishes saving. Wait for the practice menu before closing the page. Leaving during a correction prompt saves the original attempt without requiring you to enter the correction first. If saving fails, an inline message keeps you on the lesson page; returning to the menu has not been confirmed.

## Reset practice progress

Every lesson in **Practice** has a **Settings** panel, including video, assessment, and instruction lessons. Only settings applicable to that lesson are shown. Choose **Reset test progress**, then **Confirm reset**, to restart the whole lesson, including its prequiz and adaptive video selection. Reset removes your saved history and attempt state for that lesson family and cannot be undone. Cancel leaves progress intact; personal lesson settings and authored content are preserved. Course Settings does not offer reset, and MoFaCTS also blocks Practice resets for lessons assigned through a current class in which you are enrolled.

Before confirming a reset, check the lesson name shown in its Settings panel.

After a successful reset, the Settings panel closes and the lesson's dashboard progress clears. A failed reset keeps its error available in the panel.

## My Learning

Open **My learning** directly below **Practice** in the learner menu to review study sets you have already practiced. Study sets without any recorded practice are not shown. The most recently practiced set is selected by default, and you can switch between the last 7 days, the last 30 days, and all recorded practice for that set.

The page summarizes accuracy when correct/incorrect scoring applies, unique items practiced, active practice minutes, practice days, recent activity, attempts, and the last-practiced date. Model-backed study sets can also show an estimated probability of answering correctly, the challenge target, and counts above and below that target. These values are learning estimates, not grades. AutoTutor and other lesson types omit measures that do not apply rather than displaying zero or a substitute value.

Use **Refresh** to recalculate the page from your current history, or **Continue practice** to return to the selected study set. The 28-day activity strip and modeled-status graphics include adjacent numerical detail so the information does not depend on color or hover.

## Personal practice timing

Use **Settings** beside a learning-session lesson in **Practice** or **Courses**. Both menus use the same editor, and changes save automatically across launches and reloads.

During flashcard practice, **MENU** opens from the left edge and **PROGRESS** opens
from the right when progress reporting is available. SPARC lessons provide their controls within the conversation and omit the left menu tab.

Where a lesson permits learner settings, you can adjust **drill** and **review study** timing. These control how long a question remains available and how long study or feedback is shown. The available controls and allowed values depend on the lesson. Read the setting label, validation and save status.

## What is optimal learning?

Adaptive practice aims to select questions at a useful level of challenge. The memory model estimates which question would be useful to practice next based on your previous correct and incorrect answers for each concept, your overall performance, when you last saw each concept, and how much time has passed.

An incorrect answer can lower the estimated probability of success and lead to more practice. Correct answers and elapsed time also influence selection, so the order is not a fixed rule that repeats every wrong answer immediately. The aim is useful practice at an appropriate level of challenge. The lesson author chooses the desired challenge level. Model estimates help select practice items; they are not grades or a guarantee of future performance.

## Answering questions

Use practice to retrieve an answer before checking the feedback. Read the explanation after an error and try to explain the relationship in your own words. MoFaCTS can mix questions with examples, instruction, and review; the lesson determines which activities appear and when feedback is available.

**Multiple choice** presents answer options that you can select with touch, a mouse, or the keyboard. A true/false question offers two choices. Some lessons randomize options; do not rely on a choice's position when answering a later question. Demographic questions collect information without a correct answer. Assessments may withhold correctness feedback.

**Short answer and fill-in-the-blank** questions require a typed response. The lesson determines how answers are judged. Some use an authored answer key with configured tolerance for variants; SPARC dialogue can evaluate the meaning of an answer in context. Include the requested information and follow any units or precision specified in the prompt.

## Learning with a SPARC tutor

A SPARC tutor teaches and asks questions in a conversation. An instructional turn can contain an explanation, written or visual support, and a question. Read them in that order and respond to the question. A figure must finish loading before its question becomes available. If a figure or content check fails, use the displayed recovery control; the tutor cannot continue that question until its supporting content is available.

Text and fill-in responses appear as your messages. Multiple-choice and true/false selections stay marked on the original question, including after you reopen the lesson. An empty text submission leaves the question and your draft in place. On a touch device, tap the text field to open the keyboard.

### Choosing your next activity

Some SPARC lessons choose the next instructional activity for you. Others present three columns: knowledge component (KC), move, and question type. A KC is the knowledge or skill you are practicing.

**Same KC** is selected initially; choose **Next KC** first if you want another target. Then select one move and one question type. There is no default for either of those columns. As soon as both are selected, the activity starts without a second confirmation.

| Move | What you receive |
| --- | --- |
| Question (Q) | A question without a preceding explanation |
| Explain + Q | An explanation followed by a question |
| Explain + support + Q | An explanation, written support such as a worked example or comparison, and a question |
| Explain + visual + Q | An explanation, visual support, and a question |

The question types are **Text answer**, **Fill in the blank**, **Multiple choice**, and **True / false**. You can change a selection until generation begins. Earlier choices remain visible as a read-only row showing the KC choice, move, and question type.

### Reading feedback and progress

Selected multiple-choice and true/false answers show answer-key correctness immediately: green for correct and pink-red for incorrect. The tutor's fuller assessment follows. A text or fill-in response becomes green when its saved assessment adds evidence of knowledge or reduces evidence of a misconception; otherwise it becomes pink-red. Pending answers remain neutral. These colors describe that response's assessment, so later progress does not recolor earlier answers.

Open **Progress** to see the recorded turn count and the expectation and misconception meters. Scores update when an assessment is saved, even if feedback is still being prepared. The conversation's activity indicator tells you whether the tutor is assessing, preparing feedback, or creating instruction. Wait for the turn to finish before answering again or continuing from a completed lesson.

Scroll upward to reread earlier content without being pulled back to the newest message. Return to the bottom to follow new output. Wide tables scroll within the conversation, and images support the browser's normal scrolling and zooming. Lesson settings determine whether turns show KC headings and transition text.

### Returning after an interruption

Once the server accepts your submitted answer, reopening the lesson restores it and completes any missing assessment or instruction. This protection does not cover unsubmitted typing or a request that never reached the server. Saved instruction and completed assessments are reused. A loading state may remain while the saved conversation and figures are checked; a failure appears beside the affected content.

Use **Try again** when offered after initialization or generation fails. If the problem persists, send the lesson owner the lesson name and displayed error. See [Troubleshooting](Troubleshooting#students-and-teachers).

## Profile and Account Menu

Use your profile to manage your public display name and avatar, private account information, language, and learning preferences. [Profile and Account Menu](Profile-and-Account-Menu)

## Speech Recognition

![Audio settings](images/screenshots/10-audio-settings.png)

Supported lessons let you speak answers instead of typing them. To get started, open **Audio settings** from the Account menu and enable voice input.

Allow microphone access when your browser asks. Some classes and studies provide speech access through the lesson; others require a personal Google Speech key. If Audio settings asks for a key you do not have, ask your teacher or site support how speech is configured for your lesson.

When voice input is enabled for the lesson and current unit, speak your answer clearly at the question prompt. The lesson's response and feedback rules determine what happens next; a test may withhold correctness feedback. For best results, speak clearly at a normal pace in a quiet environment, and make sure your microphone is working and allowed in your browser.

## Help Page

![Student help page](images/screenshots/11-help.png)

Open **Help** for the instructions or support destination provided by your MoFaCTS site. Your teacher or site administrator chooses this content.

---

## Make your own practice material

You can create or upload lessons for your own practice using the shared authoring workflow. Start with the worked lesson package, then try it from your practice dashboard. [Create and test a lesson](Quick-Start-Content-Creation#create-and-test-a-lesson)

## See Also

- [Blocks practice mode](Blocks-practice-mode)
- [FAQ](FAQ) - Frequently asked questions
- [Glossary](Glossary) - Canonical terminology
- [Troubleshooting](Troubleshooting#students-and-teachers) - Help with signing in, lessons, audio, and progress

---
