**MoFaCTS Complete Manual**

**Table of Contents**

[[Student's Manual]{.underline}](#students-manual)

> [[Strategy]{.underline}](#strategy)
>
> [[What is optimal learning?]{.underline}](#what-is-optimal-learning)
>
> [[Testing vs. Studying]{.underline}](#testing-vs.-studying)
>
> [[What is the MoFaCTS
> system?]{.underline}](#what-is-the-mofacts-system)
>
> [[Student's progress report]{.underline}](#students-progress-report)
>
> [[Example practice]{.underline}](#example-practice)
>
> [[Issue Reporting]{.underline}](#issue-reporting)
>
> [[Types of testing]{.underline}](#types-of-testing)
>
> [[Types of feedback]{.underline}](#types-of-feedback)
>
> [[TTS Feedback]{.underline}](#tts-feedback)
>
> [[Speech Recognition]{.underline}](#speech-recognition)

[[Teacher Manual]{.underline}](#teacher-manual)

> [[Impersonating Students]{.underline}](#impersonating-students)

[[Experimenter Manual]{.underline}](#experimenter-manual)

> [[Local Install
> Instructions]{.underline}](#local-install-instructions)
>
> [[Training Definition Files
> (TDFs)]{.underline}](#training-definition-files-tdfs)
>
> [[Sample File]{.underline}](#sample-file)
>
> [[{]{.underline}](#section-5)
>
> [[\"tutor\": {]{.underline}](#tutor)
>
> [[\"setspec\": {]{.underline}](#setspec)
>
> [[\"name\": \"Internal
> Testing\",]{.underline}](#name-internal-testing)
>
> [[\"lessonname\": \"Testing
> Tdf\",]{.underline}](#lessonname-testing-tdf)
>
> [[\"userselect\": \"true\",]{.underline}](#userselect-true)
>
> [[\"stimulusfile\":
> \"testStim.json\",]{.underline}](#stimulusfile-teststim.json)
>
> [[\"isModeled\": \"false\",]{.underline}](#ismodeled-false)
>
> [[\"lfparameter\": \".85\",]{.underline}](#lfparameter-.85)
>
> [[\"simTimeout\": \"3500\",]{.underline}](#simtimeout-3500)
>
> [[\"simCorrectProb\": \"0.85\",]{.underline}](#simcorrectprob-0.85)
>
> [[\"audioInputEnabled\":
> \"true\",]{.underline}](#audioinputenabled-true)
>
> [[\"prestimulusDisplay\": \"Prestimulus Display
> Text\"]{.underline}](#prestimulusdisplay-prestimulus-display-text)
>
> [[},]{.underline}](#section-6)
>
> [[\"unit\": \[]{.underline}](#unit)
>
> [[{]{.underline}](#section-7)
>
> [[\"unitinstructions\": \"Here comes the test assessment
> session\",]{.underline}](#unitinstructions-here-comes-the-test-assessment-session)
>
> [[\"unitname\": \"Schedule
> Unit\",]{.underline}](#unitname-schedule-unit)
>
> [[\"deliveryparams\": {]{.underline}](#deliveryparams)
>
> [[\"practiceseconds\":
> \"1000000\",]{.underline}](#practiceseconds-1000000)
>
> [[\"drill\": \"7000\",]{.underline}](#drill-7000)
>
> [[\"skipstudy\": \"false\",]{.underline}](#skipstudy-false)
>
> [[\"purestudy\": \"5000\",]{.underline}](#purestudy-5000)
>
> [[\"reviewstudy\": \"6000\",]{.underline}](#reviewstudy-6000)
>
> [[\"correctprompt\": \"1000\",]{.underline}](#correctprompt-1000)
>
> [[\"fontsize\": \"2\",]{.underline}](#fontsize-2)
>
> [[\"correctscore\": \"1\",]{.underline}](#correctscore-1)
>
> [[\"incorrectscore\": \"0\",]{.underline}](#incorrectscore-0)
>
> [["allowstimulusdropping":
> "false"]{.underline}](#allowstimulusdropping-false)
>
> [[},]{.underline}](#section-8)
>
> [[\"assessmentsession\": {]{.underline}](#assessmentsession)
>
> [[\"conditiontemplatesbygroup\":
> {]{.underline}](#conditiontemplatesbygroup)
>
> [[\"groupnames\": \"A\",]{.underline}](#groupnames-a)
>
> [[\"clustersrepeated\": \"1\",]{.underline}](#clustersrepeated-1)
>
> [[\"templatesrepeated\": \"1\",]{.underline}](#templatesrepeated-1)
>
> [[\"group": \"0,t,t,0\"]{.underline}](#group-0tt0)
>
> [[},]{.underline}](#section-9)
>
> [[\"initialpositions\": \"A_1\",]{.underline}](#initialpositions-a_1)
>
> [[\"randomizegroups\":
> \"false\",]{.underline}](#randomizegroups-false)
>
> [[\"clusterlist\": \"0-0\",]{.underline}](#clusterlist-0-0)
>
> [[\"assignrandomclusters\":
> \"false\"]{.underline}](#assignrandomclusters-false)
>
> [[}]{.underline}](#section-10)
>
> [[},]{.underline}](#section-11)
>
> [[{]{.underline}](#section-12)
>
> [[\"unitinstructions\": \"Here comes the testing learning
> session.\",]{.underline}](#unitinstructions-here-comes-the-testing-learning-session.)
>
> [[\"unitinstructionsquestion\": \"Did you finish reading the
> chapter?\",]{.underline}](#unitinstructionsquestion-did-you-finish-reading-the-chapter)
>
> [[\"unitname\": \"Model Unit\",]{.underline}](#unitname-model-unit)
>
> [[\"learningsession\": {]{.underline}](#learningsession)
>
> [[\"clusterlist\": \"1-1\",]{.underline}](#clusterlist-1-1)
>
> [[\"calculateProbability\":
> \"\...\"]{.underline}](#calculateprobability-...)
>
> [[},]{.underline}](#section-13)
>
> [[\"buttontrial\": \"false\",]{.underline}](#buttontrial-false)
>
> [[\"buttonorder\": \"random\",]{.underline}](#buttonorder-random)
>
> [[\"deliveryparams\": {]{.underline}](#deliveryparams-1)
>
> [[\"feedbackType\": \"simple\",]{.underline}](#feedbacktype-simple)
>
> [[\"practiceseconds\":
> \"1000000\",]{.underline}](#practiceseconds-1000000-1)
>
> [[\"drill\": \"8000\",]{.underline}](#drill-8000)
>
> [[\"purestudy\": \"16000\",]{.underline}](#purestudy-16000)
>
> [[\"skipstudy\": \"false\",]{.underline}](#skipstudy-false-1)
>
> [[\"reviewstudy\": \"5000\",]{.underline}](#reviewstudy-5000)
>
> [[\"correctprompt\": \"1000\",]{.underline}](#correctprompt-1000-1)
>
> [[\"fontsize\": \"2\",]{.underline}](#fontsize-2-1)
>
> [[\"correctscore\": \"1\",]{.underline}](#correctscore-1-1)
>
> [[\"incorrectscore\": \"0\",]{.underline}](#incorrectscore-0-1)
>
> [[\"falseAnswerLimit\": \"3\",]{.underline}](#falseanswerlimit-3)
>
> [[\"timeuntilaudio\": \"2000\",]{.underline}](#timeuntilaudio-2000)
>
> [[\"timeuntilaudiofeedback\":
> \"500\",]{.underline}](#timeuntilaudiofeedback-500)
>
> [[\"prestimulusdisplaytime\":
> \"5000\"]{.underline}](#prestimulusdisplaytime-5000)
>
> [[}]{.underline}](#section-14)
>
> [[},]{.underline}](#section-15)
>
> [[{]{.underline}](#section-16)
>
> [[\"unitname\": \"last\",]{.underline}](#unitname-last)
>
> [[\"unitinstructions\": \"You are all
> done.\"]{.underline}](#unitinstructions-you-are-all-done.)
>
> [[}]{.underline}](#section-17)
>
> [[\]]{.underline}](#section-18)
>
> [[}]{.underline}](#section-19)
>
> [[}]{.underline}](#section-20)
>
> [[Instruction Prompts and
> Questions]{.underline}](#instruction-prompts-and-questions)
>
> [[Enabling/Disabling Speech Recognition and
> Text-to-Speech]{.underline}](#enablingdisabling-speech-recognition-and-text-to-speech)
>
> [[API Keys]{.underline}](#api-keys)
>
> [[audioInputEnabled]{.underline}](#audioinputenabled)
>
> [[audioInputSensitivity]{.underline}](#audioinputsensitivity)
>
> [[enableAudioPromptAndFeedback]{.underline}](#enableaudiopromptandfeedback)
>
> [[audioPromptSpeakingRate]{.underline}](#audiopromptspeakingrate)
>
> [[Out of Grammar Speech Inputs and
> Feedback]{.underline}](#out-of-grammar-speech-inputs-and-feedback)
>
> [[Display Parameters]{.underline}](#display-parameters)
>
> [[prestimulusDisplay]{.underline}](#prestimulusdisplay)
>
> [[prestimulusdisplaytime]{.underline}](#prestimulusdisplaytime)
>
> [[timeuntilaudio]{.underline}](#timeuntilaudio)
>
> [[timeuntilaudiofeedback]{.underline}](#timeuntilaudiofeedback)
>
> [[numButtonListImageColumns]{.underline}](#numbuttonlistimagecolumns)
>
> [[Delivery Parameters]{.underline}](#delivery-parameters)
>
> [[feedbackType]{.underline}](#feedbacktype)
>
> [[allowfeedbackTypeSelect]{.underline}](#allowfeedbacktypeselect)
>
> [[scoringEnabled]{.underline}](#scoringenabled)
>
> [[autostopTranscriptionAttemptLimit]{.underline}](#autostoptranscriptionattemptlimit)
>
> [[checkOtherAnswers]{.underline}](#checkotheranswers)
>
> [[allowstimulusdropping]{.underline}](#allowstimulusdropping)
>
> [[Button Trials]{.underline}](#button-trials)
>
> [[Unit -\> buttontrial]{.underline}](#unit---buttontrial)
>
> [[Unit -\> buttonorder]{.underline}](#unit---buttonorder)
>
> [[Unit -\> buttonoptions]{.underline}](#unit---buttonoptions)
>
> [[deliveryParams -\>
> falseAnswerLimit]{.underline}](#deliveryparams---falseanswerlimit)
>
> [[Images]{.underline}](#images)
>
> [[Learning Session
> Parameters]{.underline}](#learning-session-parameters)
>
> [[maxTrials]{.underline}](#maxtrials)
>
> [[Stimulus Files]{.underline}](#stimulus-files)
>
> [[Learning Sessions]{.underline}](#learning-sessions)
>
> [[Assessment Sessions]{.underline}](#assessment-sessions)
>
> [[Multiple Choice Coding]{.underline}](#multiple-choice-coding)
>
> [[Using HTML in Stimuli]{.underline}](#using-html-in-stimuli)
>
> [[Impersonating Students]{.underline}](#impersonating-students-1)

[[Administrator's Manual]{.underline}](#administrators-manual)

> [[Impersonating Students]{.underline}](#impersonating-students-2)

[[Programmers Manual]{.underline}](#programmers-manual)

> [[Checkout Procedure
> Specification]{.underline}](#checkout-procedure-specification)

# 

# Student's Manual

## Strategy

## What is optimal learning? 

Optimal learning is achieved through mathematical algorithms that
determine the most advantageous concept to practice next. These
algorithms control the order of the questions presented in MoFaCTS and
act to balance the level of difficulty of the practice session. Users
will be presented less frequently with items answered correctly and more
frequently with items answered incorrectly in order to maintain an
optimal level of difficulty. This level of difficulty, roughly 70%
accuracy, is neither too difficult nor too easy, ensuring students'
ability to continue progressing through the practice while still being
appropriately challenged.

## Testing vs. Studying

A common method of studying is rereading the material that will be
tested on an assessment (e.g., exam, quiz, practical, etc.). Although
common, this method is outperformed by testing oneself as a means of
studying. The testing effect refers to the finding that explicit testing
of material leads to better learning and retention than rereading the
material, especially when looking at text learning. In MoFaCTS, each
item acts as a test on that specific concept, therefore increasing
retention on the material tested.

## 

## What is the MoFaCTS system?

At a basic level, MoFaCTS functions similarly to studying using
flashcards. Instead of the student having to make individual flashcards,
choose the most important content to put on these flashcards, and decide
the order in which to practice the cards, MoFaCTS takes care of those
processes. MoFaCTS uses artificial intelligence (AI) to decide which
"card," or concept, you should practice next. This decision is made
based on a number of factors, such as your previous correct and
incorrect answers, or time and repetitions since you have seen a
concept. The system also aims to balance difficulty during a practice
session so that practice is neither too hard nor too easy. Students will
find that questions or cards answered incorrectly will appear more
frequently than concepts answered correctly. Those answered correctly
will appear occasionally to ensure that the student remembers the answer
and those answered incorrectly will appear more often until the system
decides the student has learned the concept. The goal is to have the
student perform at roughly 70% accuracy. At 70% accuracy, the student is
answering enough questions correctly to continue progressing, but is
still being challenged by the questions. After each question answered,
the system adapts to maintain the 70% accuracy rate.

> MoFaCTS, the Mobile Fact and Concept Training System, is an adaptive
> instructional system (AIS) based on the chunk theory that assumes
> learning chunks of information requires multiple trials. The main use
> of MoFaCTS is to help students learn concepts or facts. MoFaCTS runs
> in a web browser and is flexible enough for instructors to create the
> content that best suits their needs. The system is able to present
> multiple types of trials, such as multiple choice or cloze (fill in
> the blank), as well as present audio, video, or image stimuli. MoFaCTS
> can provide immediate feedback on incorrect answers. MoFaCTS uses data
> from the student's time in the system to continuously update the
> algorithm that selects the optimal trial to present next. Data taken
> into consideration when updating the algorithm includes responses
> (correct and incorrect), response time, spacing, and forgetting.
> MoFaCTS also saves progress from previous sessions so that the student
> can pick up where they left off without having to begin the practice
> over again. Overall, the system is dynamic and flexible enough to
> handle both complex and simple circumstances and to fit the needs of
> experiments and classrooms alike.

## Student's progress report

The progress report shows the student data in real time about their
performance on a specific unit within MoFaCTS. Basic data shown is
percentage correct, a count of trials completed, and time spent within
the session. If a student has practiced the same trial multiple times,
correctness on those repetitions will also be shown. The graph in the
progress report shows an up to date correctness estimate of each trial
practiced. If the student hovers their mouse over a particular bar on
the graph, it will show the name of that trial and the percentage
correct estimated for that trial. By looking at the progress report, the
student can see how much of the content has been presented already, and
which "cards" the system thinks the student has mastered.

![](./media/image15.png){width="6.5in"
height="3.6527777777777777in"}![](./media/image14.png){width="6.5in"
height="3.6527777777777777in"}

## 

## 

## 

## Example practice

![](./media/image20.png){width="6.5in" height="3.6527777777777777in"}

Example of basic cloze (fill in the blank) practice with feedback after
an incorrect answer.

![](./media/image22.png){width="6.5in" height="3.6527777777777777in"}

Example of a multimedia stimuli including both text and a corresponding
image.

![](./media/image24.png){width="6.5in" height="3.6527777777777777in"}

Example of an image stimuli.

![](./media/image9.png){width="6.5in" height="3.6527777777777777in"}

Example of multiple choice trial.

![](./media/image27.png){width="6.5in" height="3.6527777777777777in"}

Example of multiple choice trial collecting demographic information.

## Issue Reporting

Anytime there is an issue or glitch in the system, the user has the
ability to report that issue to the coding team. In the top right hand
corner of the screen, the user will see a button that says "Report
Error." Clicking that button prompts a text box to open where the user
can explain the error they experienced. The typed message will be sent
to the coding team for further investigation and eventual solution.

## Types of testing

MoFaCTS allows for two main types of testing - multiple choice and short
answer. Multiple choice trials can appear as standard multiple choice
questions or true/false questions, or can be used to collect demographic
information from the user. In multiple choice trials, the system
displays two or more answer choices in a random order. If the question
is answered incorrectly, feedback can be provided and the correct answer
will be shown for a certain amount of time as specified by the tdf. In
the case of multiple choice questions used to collect demographics, no
feedback is shown as there is no correct or incorrect answer. Short
answer trials are typically cloze questions, commonly known as fill in
the blank sentences. The process of short answer trials is more complex
as the system must now account for synonyms, spelling errors, and an
overall greater amount of variability in the responses. However, the
system can respond to incorrect answers in manners tailored to those
specific errors.

## Types of feedback

Feedback within MoFaCTS can vary depending on its level of complexity.
The simplest form of feedback on an incorrect answer is providing the
user with the correct answer for a specific amount of time as defined in
the corresponding tdf. More complex feedback can provide explanations
tailored specifically to the incorrect answer given. Refutations are a
more recent addition to the system and serve to explain why the correct
answer is correct in comparison to the incorrect answer given by the
student.

## TTS Feedback

You can enable text-to-speech feedback in two different ways: by
clicking "Feedback only" or "All" as shown below.

![](./media/image17.png){width="6.5in" height="2.638888888888889in"}

As the name suggests, when "Feedback only" is selected, only the
feedback system will have audio outputs. When "All" is selected, each
question within the chapter will be read out loud along with the
corresponding feedback once you enter your answer.

## Speech Recognition

MoFaCTS allows students to answer questions and navigate through
chapters using voice alone. To begin, navigate to your [[MoFACTS profile
page]{.underline}](https://mofacts.optimallearning.org/profile). At the
top of your screen, you will see an option to turn on/off speech
recognition as shown below.

![](./media/image10.png){width="6.078125546806649in"
height="2.032525153105862in"}

If this is your first time using speech recognition, you will first need
to set up an API key. To do this login to your Google account and
navigate to your [[Google API credentials
page]{.underline}](https://console.cloud.google.com/apis/credentials).

![](./media/image12.png){width="6.5in" height="2.8055555555555554in"}

Select the "Create Credentials" tab and click on "API Key" as shown
below.

![](./media/image16.png){width="5.692708880139983in"
height="2.547004593175853in"}

Copy your API key and return to your [[MoFACTS profile
page]{.underline}](https://mofacts.optimallearning.org/profile). Make
sure that speech recognition is turned on and click on the "Set up API
Key" button.

![](./media/image7.png){width="5.869792213473316in"
height="2.57744094488189in"}

The system will then prompt you to enter your API key as shown below.

![](./media/image25.png){width="6.5in" height="2.7291666666666665in"}

Paste in your created API key and click "Save changes". Once complete,
speech recognition is now fully enabled.

To use the speech recognition system, select a practice module and
audibly say what you think is the correct answer to the given question.
The system will then inform you that it's processing your audio input.
Once complete, it will tell you whether you were right or wrong and then
automatically move to the next question.

![](./media/image6.png){width="6.5in" height="1.1041666666666667in"}

![](./media/image8.png){width="6.5in" height="1.5833333333333333in"}

Example of system processing speech.

# Teacher Manual

Section added for new IES classroom functions specifically for real
teachers (next section is for experimenters or teachers getting into the
research).

## Impersonating Students

To impersonate a student without affecting the probability calculations,
an Administrator or Teacher can select the Impersonate button next to
the student's email address in the User Admin page. To stop
impersonating, one must log out of MoFACTs.

# Experimenter Manual

## Local Install Instructions

1.  Install latest versions of git, vagrant, virtual box, and an IDE
    > like atom

2.  Clone the project from online
    > [[https://github.com/memphis-iis/mofacts-ies]{.underline}](https://github.com/memphis-iis/mofacts-ies)

    a.  Basic cloning instructions for Atom
        > [[https://atom.io/packages/git-clone]{.underline}](https://atom.io/packages/git-clone)

3.  Place the settings.json in mofacts-ies/mofacts

4.  Place the certs in mofacts-ies/mofacts/private/certs

5.  Place the glossary in mofacts-ies

6.  Open a command window (in the example I have mofacts-ies2 which
    > contains mofacts-ies which contains mofacts)

![](./media/image21.png){width="3.9427088801399823in"
height="3.9808639545056868in"}

7.  Run vagrant up, then vagrant ssh

![](./media/image29.png){width="6.5in" height="6.930555555555555in"}

8.  Go to mofacts directory - cd mofacts/mofacts, run dos2unix if
    > needed, then ./run_meteor

![](./media/image28.png){width="4.575336832895888in"
height="4.890625546806649in"}

9.  Got to localhost:3000 in browser.... Use test login only to ensure
    > you aren't continuing a previous session when you intend to run a
    > new test. New id is required for new test, otherwise old data for
    > id is preloaded.

## Training Definition Files (TDFs)

### [Sample File]{.underline}

### {

###  \"tutor\": {

###  \"setspec\": {

###  \"name\": \"Internal Testing\",

###  \"lessonname\": \"Testing Tdf\",

###  \"userselect\": \"true\",

###  \"stimulusfile\": \"testStim.json\",

###  \"isModeled\": \"false\",

###  \"lfparameter\": \".85\",

###  \"simTimeout\": \"3500\",

###  \"simCorrectProb\": \"0.85\",

###  \"audioInputEnabled\": \"true\",

###  \"prestimulusDisplay\": \"Prestimulus Display Text\"

###  },

###  \"unit\": \[

###  {

###  \"unitinstructions\": \"Here comes the test assessment session\",

###  \"unitname\": \"Schedule Unit\",

###  \"deliveryparams\": {

###  \"practiceseconds\": \"1000000\",

###  \"drill\": \"7000\",

###  \"skipstudy\": \"false\",

###  \"purestudy\": \"5000\",

###  \"reviewstudy\": \"6000\",

###  \"correctprompt\": \"1000\",

###  \"fontsize\": \"2\",

###  \"correctscore\": \"1\",

###  \"incorrectscore\": \"0\",

### "allowstimulusdropping": "false"

###  },

###  \"assessmentsession\": {

###  \"conditiontemplatesbygroup\": {

###  \"groupnames\": \"A\",

###  \"clustersrepeated\": \"1\",

###  \"templatesrepeated\": \"1\",

###  \"group": \"0,t,t,0\"

###  },

###  \"initialpositions\": \"A_1\",

###  \"randomizegroups\": \"false\",

###  \"clusterlist\": \"0-0\",

###  \"assignrandomclusters\": \"false\"

###  }

###  },

###  {

###  \"unitinstructions\": \"Here comes the testing learning session.\",

###  \"unitinstructionsquestion\": \"Did you finish reading the chapter?\",

###  \"unitname\": \"Model Unit\",

###  \"learningsession\": {

###  \"clusterlist\": \"1-1\",

###  \"calculateProbability\": \"\...\"

###  },

###  \"buttontrial\": \"false\",

###  \"buttonorder\": \"random\",

###  \"deliveryparams\": {

###  \"feedbackType\": \"simple\",

###  \"practiceseconds\": \"1000000\",

###  \"drill\": \"8000\",

###  \"purestudy\": \"16000\",

###  \"skipstudy\": \"false\",

###  \"reviewstudy\": \"5000\",

###  \"correctprompt\": \"1000\",

###  \"fontsize\": \"2\",

###  \"correctscore\": \"1\",

###  \"incorrectscore\": \"0\",

###  \"falseAnswerLimit\": \"3\",

###  \"timeuntilaudio\": \"2000\",

###  \"timeuntilaudiofeedback\": \"500\",

###  \"prestimulusdisplaytime\": \"5000\"

###  }

###  },

###  {

###  \"unitname\": \"last\",

###  \"unitinstructions\": \"You are all done.\"

###  }

###  \]

###  }

### }

### [Instruction Prompts and Questions]{.underline}

Before each testing session, instructions may be used to prompt the
participant by setting the unitinstructions tag. This will be displayed
before the beginning of the testing session. Additionally, the
unitinstructionsquestion tag can be used to display a required yes or no
question regarding the unit that will not be counted towards unit score,
but will influence the prediction of the AI. For example: "Did you read
all of chapter 8?".

### [Enabling/Disabling Speech Recognition and Text-to-Speech]{.underline}

Within the setspec tag at the beginning of each TDF module, you can
enable/disable various types of audio/speech recognition features. This
section gives a brief overview of the available options.

**Note:** These options are only required in experiment mode. For normal
usage, the student can set them directly on their profile page.

#### API Keys

![](./media/image13.png){width="6.5in" height="0.4722222222222222in"}\
Before any audio/speech options can take effect, you first must copy and
paste your Google API key within the tags above. Once complete, place
the tags inside of the \"setspec\" tag at the beginning of the desired
TDF module.

#### audioInputEnabled

![](./media/image3.png){width="4.114583333333333in"
height="0.22916666666666666in"}

The audioInputEnabled tag is required if you wish to enable speech
recognition. To enable, place the tag above within setspec. And to
disable, simply remove.

#### audioInputSensitivity

![](./media/image1.png){width="4.760416666666667in" height="0.34375in"}

The audiInputSensitivity has a default value of 20 and is not required
for speech recognition to work. Varying it could potentially improve
speech-to-text accuracy. Its value can vary between 0 and 60.

#### enableAudioPromptAndFeedback

![](./media/image23.png){width="6.145833333333333in" height="0.28125in"}

This tag is required to allow the text-to-speech system to audibly read
questions and feedback. As with enableInputAudio, you can enable this by
placing the tag above within setspec. To disable, delete the tag.

#### audioPromptSpeakingRate

![](./media/image2.png){width="4.927083333333333in"
height="0.3229166666666667in"}

The audioPromptSpeakingRate tag adjusts how fast the text-to-speech
system speaks. This value can range between 0 and 2. With 0 being a very
slow voice and 2 being very fast. The default value is 1.

#### Out of Grammar Speech Inputs and Feedback

![](./media/image11.png){width="6.5in" height="0.3888888888888889in"}

The system can ignore out of grammar responses (random speech that does
not apply to the answer). If you wish to not ignore these items, input
"true inside the speechIgnoreOutOfGrammarResponses tag. Otherwise, when
the system detects an out of grammar response, it will display to the
student the text within the "speechOutOfGrammarFeedback" tag.

### [Display Parameters]{.underline}

#### prestimulusDisplay

![](./media/image5.png){width="4.5625in" height="0.2708333333333333in"}

The prestimulusDisplay tag sets a string to display for
prestimulusdisplaytime milliseconds before proceeding to the main
stimulus display.

#### prestimulusdisplaytime

![](./media/image18.png){width="4.78125in"
height="0.22916666666666666in"}

The prestimulusdisplaytime tag adjusts how long to display
prestimulusDisplay in milliseconds.

#### timeuntilaudio

![](./media/image4.png){width="3.4270833333333335in"
height="0.22916666666666666in"}

The timeuntilaudio tag sets how long to delay in milliseconds before
playing the audio for the main stimulus display. Note this doesn't delay
the main stimulus display.

#### timeuntilaudiofeedback

![](./media/image26.png){width="4.729166666666667in"
height="0.22916666666666666in"}

The timeuntilaudiofeedback tag sets how long to delay in milliseconds
before playing the audio for the main stimulus display feedback. Note
this doesn't delay beginning the next stimulus.

#### numButtonListImageColumns

![](./media/image19.png){width="5.020833333333333in"
height="0.22916666666666666in"}

The numButtonListImageColumns tag sets how many columns to divide up the
buttonList into when it is image responses.

### [Delivery Parameters]{.underline}

#### feedbackType 

One of "simple", "refutational", "dialogue". This determines the type of
feedback given. Refutational does a simple concept definition lookup
from the json specified at the path in settings.json -\>
definitionalFeedbackDataLocation. Dialogue initiates a conversational
prompt.

#### allowfeedbackTypeSelect

Enables the user to select one of the three feedback types. During
feedback type selection the system will first default to the user's last
choice per TDF, if that is not set then it will default to the feedback
type specified in the TDF file in feedbackType. If both are not set then
it will default to simple.

#### scoringEnabled

One of "true", "false". Turns on/off score keeping and score
presentation for a unit.

#### autostopTranscriptionAttemptLimit

Positive integer indicating the max number of times to attempt a speech
to text transcription before forcing the experiment to move on (with a
wrong answer).

#### checkOtherAnswers

One of "true", "false". Enables/disables double checking user answers
against answers for stimuli other than the current one to fine tune
answer correctness algorithm.

#### allowstimulusdropping

One of "true", "false". Enables/disables user reporting question as
incorrect. If "true" button appears in trial allowing the user to report
a question. Defaults to "false" if not specified.

### [Button Trials]{.underline}

#### Unit -\> buttontrial

One of "true", "false". Turns on button trials

#### Unit -\> buttonorder

One of "fixed", "random". Randomizes button order if set to random.

#### Unit -\> buttonoptions

Comprehensive list of all potential button options (comma separated) for
this unit, overrides whatever is in actual stim file.

#### deliveryParams -\> falseAnswerLimit

Max number of wrong answers to display as options.

#### Images

In button trials where responseType == \"image\" the responses are
interpreted as image paths and feedback is presented as an image.

### [Learning Session Parameters]{.underline}

#### maxTrials 

Integer from 1 - infinity. After the given number of trials have been
completed, the unit will count as finished. This is in addition to timed
limits on learning sessions.\
***Note: currently only in mofacts3 branch***

## Stimulus Files

{

\"setspec\": {

\"clusters\": \[

{

\"stims\": \[

{

\"response\": {

\"correctResponse\": \"correct\",

\"incorrectResponses\": \[

\"wrong 1\",

\"wrong 2\",

\"wrong 3\"

\]

},

\"display\": {

\"clozeText\": \"Each deal consists of two parts -- the
\_\_\_\_\_\_\_\_\_\_, where the four players bid in a clockwise rotation
describing their hands, the play, where the side that wins the bidding
\_\_\_\_\_\_\_\_\_\_ tries to take the tricks necessary to fulfill their
contract and scoring.\",

\"text\":\"\",

\"audioSrc\":\"sounds/music2/1.mp3\",

\"imgSrc\":\"images/TNplants/6151_IMG00198.JPG\",

\"videoSrc\":\"https://bart.binarydolphin.com/shortfriends.webm\"

},

\"alternateDisplays\": \[

{

\"clozeText\": \"Alt 0 \_\_\_\_ here\"

}

\],

> \"parameter\": \"-0.479299999999998\"

}

\]

}

\]

}

}

clozeText and text are mutually exclusive. Any other combination of
display tags are displayed/played simultaneously.

## Learning Sessions

## Assessment Sessions

An Assessment Session portion of a TDF is a uniquely tailored set of
unit "rules" that defines the encoding of the schedule creation process.
Each tag in the document binds a value to be sequentially processed by
the Assessment Session's corresponding Java class. **TDF documents made
before the writing of this manual will need to have some tag names
updated to match those found here.** Previous tag names can be found in
the example under each entry.

**[Group Names]{.underline}**

Contains single-character group names for each set of templates A to *K*
(e.g. A, B, C, ... *K*).

ex. *\<groupnames>*A B C*\</groupnames>*

*Three groups labeled A, B, and C.*

**[Clusters Repeated]{.underline}**

Contained integers determine the number of times a cluster will repeat
in a template.

ex. *\<clustersrepeated>*1 3 3*\</clustersrepeated>* \**Previously
\<grouptemplatesizes>*

*Clusters will be displayed once in group A, repeated three times in
both groups B and C*

**[Templates Repeated]{.underline}**

Contained integers determine the number of times a template will repeat.

ex. *\<templatesrepeated>*2 2 2*\</templatesrepeated>* \**Previously
\<grouptemplatenum>*

*Groups A, B, and C will all be presented twice.*

**[Group]{.underline}**

Used to edit individual templates, to configure which stimulus will be
used (or whether the stimulus selected will be random), forwards or
backwards processing (recently deprecated), the type of session
(assessment, test, etc.) and the position of the group in a schedule.
The arrangement of group options correspond directly to the initial
positions, like so:

( a ) ( b ) ( c ) ( d ) ( e ) ( f )

0,f,t,0 0,f,t,0 0,f,t,0 0,f,t,1 0,f,t,1 0,f,t,1

( a ) ( b ) ( c ) ( d )( e ) ( f )

A_1 A_2 A_3 A_1 A_2 A_3

Note that when A_1 occurs a second time in the initial positions, the
4th parameter of the corresponding group is **1**. The following B_1 and
C_1 groups are also in the "first" position (since the positions are
indexed beginning at zero).

ex. 0,f,t,8

*Stimulus in the 0th position of the cluster will be used, test session,
8th position in group arrangement (remember that the index begins at 0,
so visually the group will be in the 9th position)*

**[Initial Positions]{.underline}**

An initial, visual arrangement of each group index.

ex.

*\<initialpositions>* \**Previously \<conditionpositionsbygroup>*

A_1 A_2 A_1

B_1 B_2 B_1

C_1 C_2 C_1

*\</initialpositions>*

*Each template of a new index is in the 0th position. In this example,
the **second** A_1, B_1, and C_1 are all indexed at position 2 of 0-2.
A_2, B_2, and C_2 are in the 0th position, since they occur for a first
and only one time.*

**[Randomize Groups]{.underline}**

Boolean value that determines randomization within a group name.

ex*. \<randomizegroups>*true*\</randomizegroups>* \**Previously
\<randomizeconditionsbygroup>*

**[Cluster List]{.underline}**

Clusters to be used by groups.

ex. *\<clusterlist>*0-7*\</clusterlist>*

*If there are 10 clusters, only 0-7 will be used*

**[Assign Random Clusters]{.underline}**

Boolean value that determines if clusters are to be randomly assigned to
groups.

ex. *\<assignrandomclusters>*false*\</assignrandomclusters>*

**[Permute Final Result]{.underline}**

ex. *\<permutefinalresult>*0-10*\</permutefinalresult>*

*or*

*\<permutefinalresult>*0-3 4-7 8-10*\</permutefinalresult>*

*Both of the above are acceptable forms, the latter being the format for
partitioned permutations*

## Multiple Choice Coding 

## Using HTML in Stimuli

MoFaCTS runs in HTML5, which gives the system a wide array of
capabilities. The HTML coding can be used to alter the appearance of
trials by bolding or italicizing text as well as to add images to the
trials. This specific function of MoFaCTS allows the system to adapt to
multimedia trials containing both images and text. See the example below
for further explanation.

![](./media/image22.png){width="6.5in" height="3.6527777777777777in"}

The screenshot above corresponds to the below coding.

\<cluster>

\<displayType>Cloze\</displayType>

\<display>\<!\[CDATA\[The \_\_\_\_\_\_\_\_\_\_ result from a repeating
pattern of units called \<b>sarcomeres\</b> within each muscle
fiber.\<br>\<img
src=\"/images/AP/AP9/sarcoplasm.jpg\"\>\]\]\>\</display>

\<display>\<!\[CDATA\[The striations result from a repeating pattern of
units called \_\_\_\_\_\_\_\_\_\_ within each muscle fiber\<br>\<img
src=\"/images/AP/AP9/sarcoplasm.jpg\"\>\]\]\>\</display>

\<response>sarcoplasm\</response>

\<response>myofibrils fig\</response>

\<parameter>0,.7\</parameter>

\<parameter>0,.7\</parameter>

\<tags>

\<weightGroup>21\</weightGroup>

\<orderGroup>1\</orderGroup>

\<corefClusters>1\</corefClusters>

\<corefClusterTotalWeight>10\</corefClusterTotalWeight>

\<corefClusterBackwardWeight>2\</corefClusterBackwardWeight>

\<corefClusterForwardWeight>7\</corefClusterForwardWeight>

\<rootDistance>2\</rootDistance>

\<startDistance>0\</startDistance>

\</tags>

\<tags>

\<weightGroup>21\</weightGroup>

\<orderGroup>1\</orderGroup>

\<semanticRole>ARG2\</semanticRole>

\<rootDistance>4\</rootDistance>

\<startDistance>10\</startDistance>

\</tags>

\</cluster>

In the cluster above, the initial coding *\<!\[CDATA\[* indicates that
basic HTML functions can now be used within the cluster. In the second
sentence, the word **sarcomeres** is bolded in the trial by inserting
the appropriate HTML tags before and after the word
(\<b>sarcomeres\</b>). This particular cluster also has an image
associated with it, as seen above, which is referenced by the \<img
src=\"/images/AP/AP9/sarcomeres.jpg\"\> at the end of each sentence. The
image tag refers to the image's specific location in the file directory
of the MoFaCTS program. The image tag could be placed before the cloze
text to show the image at the top of the screen.

## Impersonating Students

To impersonate a student without affecting the probability calculations,
an Administrator or Teacher can select the Impersonate button next to
the student's email address in the User Admin page. To stop
impersonating, one must log out of MoFACTs.

# Administrator's Manual

Database queries

> db.getCollection(\'loginTimes\').find({},{\_id:false,timestamp:true})

Example settings.json file:

{

\"prod\":true,

\"definitionalFeedbackDataLocation\":\"/path/to/glossary-machine-dictionary-tagged.json\",

\"ROOT_URL\":\"https://\<your site>\",

\"MAIL_URL\":\"smtp://\<location>\",

\"logNotice\": \"PRODUCTION CONFIG\",

\"google\": {

\"clientId\": \"\<redacted>\",

\"secret\": \"\<redacted>\"

},

\"owner\": \"example1\@gmail.com\",

\"initRoles\": {

\"admins\": \[\"example1\@gmail.com\",\"example2\@gmail.com\"\],

\"teachers\": \[\"example3\@gmail.com\"\]

},

\"protectionKey\": \"\<numbers/letters>\",

\"debug\":true

}

MAIL_URL - smtp endpoint for sending out error reports to admin users

## Impersonating Students

To impersonate a student without affecting the probability calculations,
an Administrator or Teacher can select the Impersonate button next to
the student's email address in the User Admin page. To stop
impersonating, one must log out of MoFACTs.

# Programmers Manual

## Checkout Procedure Specification

This is a checklist for basic functions that must work before pushing to
production.

1.  Main user session scenario activities

    a.  Home button

        i.  Returns to role activity list

    b.  Login

        i.  Gmail

        ii. SSO

        iii. Experiment

        iv. Test user local

    c.  TDF Practice +

        i.  Button selection of allowed TDF files

        ii. All tdf begin with preliminary definition of stimuli, TTS,
            > speech recognition, initial shuffling of clusters,
            > initially shuffling of clusters by subset (swapping),
            > prestimulus (intertrial) duration, and mode of feedback:
            > simple, explanatory or dialogue

            1.  Explanatory feedback uses glossary for each tdf to
                > trigger customized feedback (it is a subtype for the
                > Drill trials)

            2.  Dialogue feedback calls AO's code then returns to the
                > problem selection loop (it is a subtype for the Drill
                > trials)

        iii. TDF has a fixed order sequence of n units

        iv. Stimuli files

            1.  Used to populate trials for TDF

                a.  Hierarchical, i.e. Clusters contain Stimuli, which
                    > have subparts

                b.  Support text (and subtype cloze), image, sound,
                    > video, in combinations

                    i.  Cloze items provide knockout of the response in
                        > the text string using underscores

                        1.  All instances of response in sentence are
                            > removed for underlines/hints with the same
                            > pattern

                        2.  Hints are underlined

                        3.  Each missing syllable of each word gets 4
                            > underline characters in the case of hints

                c.  Item level parameter set for use by learning session
                    > units

                d.  Button option list for multiple choice

                e.  Information on the features of the stimuli for use
                    > by learning sessions

        v.  Instructional units (i.e. no trials are given, other types
            > are practice units)

            1.  HTML text for specific durations (reading unit) or until
                > continue

            2.  Simple image and continue button

        vi. Learning and Assessment session deliver trials according to
            > certain guidelines

            1.  Delivery of items should be centered on the screen

            2.  Multipart stimuli have fixed screen positions

        vii. Learning session units

             1.  Always a variety of drill

                 a.  Can be configured for buttons in stimuli and unit
                     > specification

             2.  Based on a model that is included in the tdf as
                 > javascript

                 a.  Model produces a probability and a number of hints
                     > to be given

                     i.  Requires a data object with all the students
                         > prior practice with the tdf over multiple
                         > prior sessions

             3.  Selection function is used to pick items according to
                 > stimuli parameters

                 a.  thresholdCeiling is main version

             4.  Stimulus file contains additional parameters that may
                 > be applied to model

                 a.  Typically such practice is neverending

             5.  A threshold for completion is also available, or a min
                 > max threshold

             6.  All data is recorded regarding what and when stimuli
                 > are recorded (or can be inferred easily from other
                 > values)

                 a.  Correctness, time, latency of events, student
                     > response, stimulus, tdf, student id, item id,
                     > cluster id, and features

        viii. Assessment session units

              1.  These units are before or after learning sessions, and
                  > involve a planned sequence

                  a.  A set of clusters is specified

                  b.  The clusters are assigned to groups of templates
                      > of a particular length

                      i.  E.g. 5 groups each with 3 templates each
                          > involving 4 repetitions: this would require
                          > 15 clusters

                  c.  Each repetition for each group specifies a
                      > repetition

                      i.  1st position specifies an item in the cluster
                          > or r or z

                      ii. 2nd position specifies fill-in (simple text)
                          > response or button matrix

                      iii. 3rd position specifies the trial type d,t,s,f

                           1.  Can be configured for buttons in stimuli
                               > and unit specification

                           2.  Trial time values set in deliveryparams

                      iv. 4th position specifies the sequence position
                          > of that repetition from 0 for the 1st
                          > repetition

                  d.  Groups are sequenced into "initial positions"

                  e.  Initial positions are made final after permuting
                      > (or not) with sequential subsets

        ix. Long-term timer units

            1.  Allow randomization into different durations until
                > recall email sent through Turk

        x.  Practice units have delivery parameters

        xi. Event durations set in delivery parameters

            1.  Stimuli can be lagged from trial presentation start to
                > allow for attention shift (not counted in other
                > durations) which results in prestimulusdisplay

            2.  Pure study duration set for study and familiarization
                > trials

            3.  Drill timeout duration (applies to Tests also)

            4.  Review time

            5.  Skip study (allowing student to choose review or study
                > or familiarization time)

            6.  Correctness feedback scoring controlled in delivery
                > parameters (cannot be turned off currently?)

        xii. ~~Practice units can be set to use buttons or text
             > responses with enter key~~

             1.  ~~Assessment practice units allow mixed response
                 > types~~

        xiii. 

    d.  Progress report

        i.  This lists time spent, trials completed, percent correct, a
            > learning curve chart, and reports on each item with
            > tooltips

            1.  All this is scoped for the current tdf, unless scope is
                > changed by the student

            2.  Time spent is total clock time, or very close.

                a.  Ideally it does not include continue button time,
                    > but does include drill, review and dialogue. Since
                    > this is a progress report and not a test report,
                    > it does not include any pure assessment times
                    > (test trials without feedback)

    e.  Error report

        i.  Provides simple session info (non trackable info) and a
            > message from the user to the developers

    f.  Logout

2.  Main teacher scenario activities

    a.  Login

        i.  Gmail

        ii. SSO controlling login (Southwest teacher IES logins)

    b.  Class Edit

        i.  Name class & add students

    c.  Content Generation

        i.  Either from preexisting template file or pasted text

            1.  Templates uploaded manually

        ii. If pasted, after wait time, cloze are presented

        iii. Cloze show sentence and fill in in separate cols (also
             > priority score if AO stimuli with such score)

             1.  Allow sorting

             2.  Allow deletion

             3.  Allow editing

        iv. Saving finalizes content with a name allowing assignment to
            > classes

    d.  Chapter Assignments

        i.  Content finalized is assigned to classes

    e.  Instructor Reporting

        i.  Teacher specifies scope of report

        ii. Student results in table with trials, percent correct and
            > time in minutes

        iii. Same record as student sees available by click on ID, with
             > overlay of class average performance

3.  Main experimenter scenario activities

    a.  Special tdf tag allows no password login for experiments

        i.  Goes straight to practice without rest of system

    b.  Use of no password login with Amazon Turk configuration allows
        > Turk integration

    c.  Mechanical Turk

        i.  Turk teacher interface allows payment of HIT and bonusing
            > (according to tdf figure)

        ii. AWS User Profile Data

            1.  Allows input

    d.  Download User Log Data

        i.  Student actions

            1.  For each TDF

        ii. Teacher actions (not DataShop)

    e.  Content and File Uploading

        i.  Xml tdfs

        ii. JSON stim files

        iii. Public directory media files

4.  Main admin scenario activities

    a.  Show Disabled TDFs +

        i.  Interface for hiding tdfs that should not be public

    b.  User Admin

        i.  Interface for changing user roles either to teacher or admin

Notes to self (Pavlik) based on this analysis

TTS and SR controls should only be shown once TDF practice is chosen

Disabled tdfs should be under tdf practice

TDF practice should be renamed

Group buttons by role

Create new role

Teachers need to be able to create class login pages

Optional components should not be needed to run

Glossary

Certs (if not needed locally)

Hint syllables should be a tag in TDF not assumed to run at all times

Dialogue should not switch screens\...
