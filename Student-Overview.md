# Student Overview

**Last Updated:** 2026-04-23 | **For:** Students

## Start Here

Practice now: [Student Dashboard and Practice Basics](#learning-dashboard)

## What is the MoFaCTS system?

MoFaCTS (Mobile Fact and Concept Training System) is like smart flashcards that adapt to help you learn better and remember longer. Instead of making individual flashcards, choosing content, and deciding what order to practice them, your teacher creates the lessons and MoFaCTS handles the rest.

The system works in any web browser and supports multiple question types including multiple choice and fill-in-the-blank, with audio, video, or image content. When you answer incorrectly, you get immediate feedback. The system uses AI to learn from your performance and automatically picks the optimal question to show you next, considering your correct and incorrect responses, how long you take to answer, when you last saw each question, and how much you've forgotten over time. Your progress saves automatically between sessions so you can always pick up where you left off.

Whether you're using MoFaCTS for classroom learning, homework assignments, or research experiments, the system adapts to fit your needs.

### Learning Dashboard
<Example" src="https://github.com/user-attachments/assets/a2574e9a-d24d-4437-ba2e-517170ce4544" />
<img width="3122" height="1488" alt="Screenshot 2026-04-23 164831" src="https://github.com/user-attachments/assets/a2574e9a-d24d-4437-ba2e-517170ce4544" />

![Annotated student dashboard](![alt](url))

Annotations:
1. Lesson search bar
2. Lesson metrics table
3. Start/Continue action buttons
4. Audio/TTS availability icons

The Learning Dashboard is your home base for all practice activities. When you open it, you'll see a search bar at the top where you can find lessons quickly by name or tag, and below that, a table listing all your available lessons.

Your dashboard can include lessons from several sources at the same time:
- lessons you own
- lessons your account has been explicitly shared on
- lessons marked public by their owner through `setspec.userselect = "true"`
- lessons assigned to you through a valid class/course assignment

For each lesson, the dashboard shows how many questions you've answered (Total Trials), your correctness percentage across all attempts (Overall Accuracy), and your performance on the most recent 10 trials (Last 10 Accuracy). You can also see how many minutes you've spent practicing (helpful for meeting course requirements), how many different concepts you've encountered (Items Practiced), how many separate days you've practiced, and when you last worked on the lesson. Small icons indicate whether text-to-speech (headphones icon) or speech recognition (microphone icon) features are available for that lesson.

Lessons you haven't started yet show a green **Start** button. Once you begin, that changes to a blue **Continue** button and all your statistics become visible. The dashboard automatically sorts your recently practiced lessons to the top, making it easy to jump right back in.

If you do not see an expected lesson, confirm that your enrollment and assignment were recorded for the correct class/section. Public lessons and explicitly shared lessons can appear without any class assignment.

### What is optimal learning?

Optimal learning means keeping you at the right difficulty level - not too hard, not too easy - so you learn most effectively. The AI predicts which question you should practice next based on your previous correct and incorrect answers for each concept, your overall performance, when you last saw each concept, and how much time has passed.

Questions you answer incorrectly will appear more frequently, while those you answer correctly appear less often (though still occasionally to ensure you remember them). This balances the difficulty to keep you challenged but not frustrated. The system aims to keep you at roughly 70-95% accuracy - the sweet spot where you're succeeding often enough to stay motivated but making enough mistakes to keep improving. The exact optimal level is still under investigation.

### Testing vs. Studying

Testing yourself is a more effective study method than simply rereading material. Research shows that actively retrieving information from memory (testing) leads to better learning and retention than passively reviewing the same content, especially for text-based learning. This is called the testing effect.

Each question in MoFaCTS is a test of that specific concept. By repeatedly testing yourself, you build stronger, longer-lasting memories than you would by just reading the material over and over.

### Types of testing

MoFaCTS supports two main question types: multiple choice and short answer.

**Multiple choice** questions can appear as standard multiple-choice with two or more answer options, true/false questions, or demographic questions to collect information about you. Answer choices appear in random order. If you answer incorrectly, the system shows the correct answer and may provide explanation feedback. Demographic questions have no correct answer, so no feedback is shown.

**Short answer** questions (also called "cloze" or fill-in-the-blank) require you to type your response. The system handles this complexity by accepting synonyms, accounting for spelling errors, and managing variations in how you might phrase your answer.

### Speech Recognition

MoFaCTS lets you answer questions and navigate using your voice alone. To get started, go to your profile page and toggle on the speech recognition option at the top of your screen.

**Setting up your API key** (first time only):

1. Log in to your Google account and visit your [Google API credentials page](https://console.cloud.google.com/apis/credentials)
2. Click "Create Credentials" then "API Key"
3. Copy your API key and return to your MoFaCTS profile page
4. Click "Set up API Key" and paste your key, then click "Save changes"

This API-key setup applies to the normal profile flow. If your class uses an experiment login with embedded API keys, your lesson may work without storing a personal key. See [Audio & Speech Settings: API Key Usage](Audio-and-Speech-Settings#api-key-usage), [Experiment Logins](Audio-and-Speech-Settings#experiment-logins-embedded-keys), and [Normal Profile Flow](Audio-and-Speech-Settings#normal-profile-flow).

Once enabled, select a practice lesson and speak your answer clearly when each question appears. The system will process your audio, tell you whether you were correct, and automatically move to the next question. For best results, speak clearly at a normal pace in a quiet environment, and make sure your microphone is working and allowed in your browser.

>  **For Teachers:** See the **[Audio & Speech Settings](Audio-and-Speech-Settings)** guide for detailed configuration options for speech recognition and text-to-speech in your lessons.

---

## See Also

- [FAQ](FAQ) - Frequently asked questions
- [Glossary](Glossary) - Canonical terminology
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow) - Instructor-side assignment checks

---




