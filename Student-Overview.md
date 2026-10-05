# Student Overview

**Last Updated:** 2026-09-04 | **For:** Students

## What is the MoFaCTS system?

MoFaCTS, the Mobile Fact and Concept Training System, is a web-based adaptive learning system. For students, it can feel like smart flashcards that adapt to help you learn better and remember longer. Instead of making individual flashcards, choosing content, and deciding what order to practice them, your teacher creates the lessons and MoFaCTS handles the rest.

The system works in any web browser and supports multiple question types including multiple choice and fill-in-the-blank, with audio, video, or image content. When you answer incorrectly, you get immediate feedback. The system uses AI-style adaptive learning models to learn from your performance and automatically pick the optimal question to show you next, considering your correct and incorrect responses, how long you take to answer, when you last saw each question, and how much you've forgotten over time. Your progress saves automatically between sessions so you can always pick up where you left off.

Whether you're using MoFaCTS for classroom learning, homework assignments, or research experiments, the system adapts to fit your needs.

### Sign In

![MoFaCTS sign-in screen](images/screenshots/01-sign-in.png)

Use the sign-in page your teacher, researcher, or site administrator gives you. Some courses use normal email/password accounts, while some research studies use experiment-specific sign-in links.

### Learning Dashboard

![Learning dashboard](images/screenshots/05-learning-dashboard.png)

The Learning Dashboard is your home base for all practice activities. When you open it, you'll see a search bar at the top where you can find lessons quickly by name or tag, and below that, a table listing all your available lessons.

Your dashboard can include lessons from several sources at the same time:
- lessons you own
- lessons your account has been explicitly shared on
- lessons marked public by their owner through `setspec.userselect = "true"`
- lessons assigned to you through a valid class/course assignment

For each lesson, the dashboard shows how many questions you've answered (Total Trials), your correctness percentage across all attempts (Overall Accuracy), and your performance on the most recent 10 trials (Last 10 Accuracy). You can also see how many minutes you've spent practicing (helpful for meeting course requirements), how many different concepts you've encountered (Items Practiced), how many separate days you've practiced, and when you last worked on the lesson. Small icons indicate whether text-to-speech (headphones icon) or speech recognition (microphone icon) features are available for that lesson.

Lessons you haven't started yet show a green **Start** button. Once you begin, that changes to a blue **Continue** button and all your statistics become visible. The dashboard automatically sorts your recently practiced lessons to the top, making it easy to jump right back in.

Every lesson in **Practice** has a **Settings** panel, including video, assessment, and instruction lessons. Only settings applicable to that lesson are shown. Choose **Reset test progress**, then **Confirm reset**, to restart the whole lesson, including its prequiz and adaptive video selection. Reset removes your saved history and attempt state for that lesson family and cannot be undone. Cancel leaves progress intact; personal lesson settings and authored content are preserved. Course Settings does not offer reset, and MoFaCTS also blocks Practice resets for lessons assigned through a current class in which you are enrolled.

The confirmation belongs to the lesson family selected through that lesson's **Settings** button. It remains attached to the selected lesson when resetting progress, sorting, or filtering changes the list. Opening another lesson's settings starts a separate confirmation.

If you do not see an expected lesson, confirm that your enrollment and assignment were recorded for the correct class/section. Public lessons and explicitly shared lessons can appear without any class assignment.

On narrow screens, the dashboard changes from a table into stacked lesson cards:

![Learning dashboard on mobile](images/screenshots/12-learning-dashboard-mobile.png)

### Courses and Progressive Practice

Open **Courses** to see lessons assigned through your classes. A progressive lesson appears as an ordered series of ordinary lesson rows. You can start any member by itself. On the second and later members, **Progressive** starts one adaptive practice session containing that member and all earlier members in the series.

Use **Settings** beside a learning-session lesson in Courses or Practice to edit your personal practice settings. Both menus use the same editor, and changes save automatically. These settings follow the lesson across launches and reloads. For progressive practice through a selected lesson, that lesson's settings apply to the combined session; earlier lessons' personal settings do not replace them.

Turn on **Newest first** at the top of the group to assemble the selected lesson first, then earlier lessons in reverse order. Leave it off for the original earliest-to-latest order. Items within each lesson keep their order, and the selected lesson still supplies the practice settings. Shared clusters remain grouped together; the adaptive model still selects each next practice item, including previously practiced items as needed under optimal learning theory. Reloading an open session keeps its chosen order.

Progressive practice does not have a separate completion state or fixed ending; you can practice for as long as you choose. Your work is saved under each original lesson, so practice completed in the combined session contributes to the correct individual lesson history and is available the next time you open that lesson from Courses or Practice.

### My Learning

Open **My learning** directly below **Practice** in the learner menu to review study sets you have already practiced. Study sets without any recorded practice are not shown. The most recently practiced set is selected by default, and you can switch between the last 7 days, the last 30 days, and all recorded practice for that set.

The page summarizes accuracy when correct/incorrect scoring applies, unique items practiced, active practice minutes, practice days, recent activity, attempts, and the last-practiced date. Model-backed study sets can also show an estimated probability of answering correctly, the challenge target, and counts above and below that target. These values are learning estimates, not grades. AutoTutor and other lesson types omit measures that do not apply rather than displaying zero or a substitute value.

Use **Refresh** to recalculate the page from your current history, or **Continue practice** to return to the selected study set. The 28-day activity strip and modeled-status graphics include adjacent numerical detail so the information does not depend on color or hover.

### What is optimal learning?

Optimal learning means keeping you at the right difficulty level - not too hard, not too easy - so you learn most effectively. The AI predicts which question you should practice next based on your previous correct and incorrect answers for each concept, your overall performance, when you last saw each concept, and how much time has passed.

Questions you answer incorrectly will appear more frequently, while those you answer correctly appear less often (though still occasionally to ensure you remember them). This balances the difficulty to keep you challenged but not frustrated. The system aims to keep you at roughly 70-95% accuracy - the sweet spot where you're succeeding often enough to stay motivated but making enough mistakes to keep improving. The exact optimal level is still under investigation.

### Testing vs. Studying

Testing yourself is a more effective study method than simply rereading material. Research shows that actively retrieving information from memory (testing) leads to better learning and retention than passively reviewing the same content, especially for text-based learning. This is called the testing effect.

Each question in MoFaCTS is a test of that specific concept. By repeatedly testing yourself, you build stronger, longer-lasting memories than you would by just reading the material over and over.

### Types of testing

MoFaCTS supports two main question types: multiple choice and short answer.

**Multiple choice** questions can appear as standard multiple-choice with two or more answer options, true/false questions, or demographic questions to collect information about you. Answer choices appear in random order. If you answer incorrectly, the system shows the correct answer and may provide explanation feedback. Demographic questions have no correct answer, so no feedback is shown.

Each new question starts without the previous answer's interaction highlight, including when answer text repeats. Touchscreen taps do not apply hover styling. Keyboard navigation and visible keyboard focus remain available.

**Short answer** questions (also called "cloze" or fill-in-the-blank) require you to type your response. The system handles this complexity by accepting synonyms, accounting for spelling errors, and managing variations in how you might phrase your answer.

### Profile and Account Menu

Use the Account menu in the top-right corner to open your Profile. Profile lets you set your display name, choose an avatar using initials, an icon, or an uploaded picture, and manage your personal OpenRouter settings for later AI-assisted content creation.

Your email is used for login. Your display name and avatar are the public identity shown in the Account menu. See [Profile and Account Menu](Profile-and-Account-Menu).

### Speech Recognition

![Audio settings](images/screenshots/10-audio-settings.png)

MoFaCTS lets you answer questions and navigate using your voice alone. To get started, open **Audio settings** from the Account menu and enable voice input.

**Setting up your API key** (first time only):

1. Log in to your Google account and visit your [Google API credentials page](https://console.cloud.google.com/apis/credentials)
2. Click "Create Credentials" then "API Key"
3. Copy your API key and return to MoFaCTS Audio settings
4. Paste your key in the Google Speech API key field, then save

This API-key setup applies to the normal profile flow. If your class uses an experiment login with embedded API keys, your lesson may work without storing a personal key. See [Audio & Speech Settings: API Key Usage](Audio-and-Speech-Settings#api-key-usage), [Experiment Logins](Audio-and-Speech-Settings#experiment-logins-embedded-keys), and [Normal Profile Flow](Audio-and-Speech-Settings#normal-profile-flow).

Once enabled, select a practice lesson and speak your answer clearly when each question appears. The system will process your audio, tell you whether you were correct, and automatically move to the next question. For best results, speak clearly at a normal pace in a quiet environment, and make sure your microphone is working and allowed in your browser.

>  **For Teachers:** See the **[Audio & Speech Settings](Audio-and-Speech-Settings)** guide for detailed configuration options for speech recognition and text-to-speech in your lessons.

### Help Page

![Student help page](images/screenshots/11-help.png)

The Help page collects student-facing setup notes and links back to the wiki when you need more detail.

---

## See Also

- [FAQ](FAQ) - Frequently asked questions
- [Glossary](Glossary) - Canonical terminology
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow) - Instructor-side assignment checks

---




