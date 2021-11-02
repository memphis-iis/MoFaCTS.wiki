MoFaCTS Complete Manual

Table of Contents
Student’s Manual
Strategy
What is optimal learning?
Testing vs. Studying
What is the MoFaCTS system?
Student’s progress report
Example practice
Issue Reporting
Types of testing
Types of feedback
TTS Feedback
Speech Recognition
Teacher Manual
Impersonating Students
Experimenter Manual
Local Install Instructions
Training Definition Files (TDFs)
Sample File
{
"tutor": {
"setspec": {
"name": "Internal Testing",
"lessonname": "Testing Tdf",
"userselect": "true",
"stimulusfile": "testStim.json",
"isModeled": "false",
"lfparameter": ".85",
"simTimeout": "3500",
"simCorrectProb": "0.85",
"audioInputEnabled": "true",
"prestimulusDisplay": "Prestimulus Display Text"
},
"unit": [
{
"unitinstructions": "Here comes the test assessment session",
"unitname": "Schedule Unit",
"deliveryparams": {
"practiceseconds": "1000000",
"drill": "7000",
"skipstudy": "false",
"purestudy": "5000",
"reviewstudy": "6000",
"correctprompt": "1000",
"fontsize": "2",
"correctscore": "1",
"incorrectscore": "0",
”allowstimulusdropping”: “false”
},
"assessmentsession": {
"conditiontemplatesbygroup": {
"groupnames": "A",
"clustersrepeated": "1",
"templatesrepeated": "1",
"group”: "0,t,t,0"
},
"initialpositions": "A_1",
"randomizegroups": "false",
"clusterlist": "0-0",
"assignrandomclusters": "false"
}
},
{
"unitinstructions": "Here comes the testing learning session.",
"unitinstructionsquestion": "Did you finish reading the chapter?",
"unitname": "Model Unit",
"learningsession": {
"clusterlist": "1-1",
"calculateProbability": "..."
},
"buttontrial": "false",
"buttonorder": "random",
"deliveryparams": {
"feedbackType": "simple",
"practiceseconds": "1000000",
"drill": "8000",
"purestudy": "16000",
"skipstudy": "false",
"reviewstudy": "5000",
"correctprompt": "1000",
"fontsize": "2",
"correctscore": "1",
"incorrectscore": "0",
"falseAnswerLimit": "3",
"timeuntilaudio": "2000",
"timeuntilaudiofeedback": "500",
"prestimulusdisplaytime": "5000"
}
},
{
"unitname": "last",
"unitinstructions": "You are all done."
}
]
}
}
Instruction Prompts and Questions
Enabling/Disabling Speech Recognition and Text-to-Speech
API Keys
audioInputEnabled
audioInputSensitivity
enableAudioPromptAndFeedback
audioPromptSpeakingRate
Out of Grammar Speech Inputs and Feedback
Display Parameters
prestimulusDisplay
prestimulusdisplaytime
timeuntilaudio
timeuntilaudiofeedback
numButtonListImageColumns
Delivery Parameters
feedbackType
allowfeedbackTypeSelect
scoringEnabled
autostopTranscriptionAttemptLimit
checkOtherAnswers
allowstimulusdropping
Button Trials
Unit -> buttontrial
Unit -> buttonorder
Unit -> buttonoptions
deliveryParams -> falseAnswerLimit
Images
Learning Session Parameters
maxTrials
Stimulus Files
Learning Sessions
Assessment Sessions
Multiple Choice Coding
Using HTML in Stimuli
Impersonating Students
Administrator’s Manual
Impersonating Students
Programmers Manual
Checkout Procedure Specification



Student’s Manual
	
Strategy

What is optimal learning? 
	Optimal learning is achieved through mathematical algorithms that determine the most advantageous concept to practice next. These algorithms control the order of the questions presented in MoFaCTS and act to balance the level of difficulty of the practice session. Users will be presented less frequently with items answered correctly and more frequently with items answered incorrectly in order to maintain an optimal level of difficulty. This level of difficulty, roughly 70% accuracy, is neither too difficult nor too easy, ensuring students’ ability to continue progressing through the practice while still being appropriately challenged. 

Testing vs. Studying
	A common method of studying is rereading the material that will be tested on an assessment (e.g., exam, quiz, practical, etc.). Although common, this method is outperformed by testing oneself as a means of studying. The testing effect refers to the finding that explicit testing of material leads to better learning and retention than rereading the material, especially when looking at text learning. In MoFaCTS, each item acts as a test on that specific concept, therefore increasing retention on the material tested.

What is the MoFaCTS system?
	At a basic level, MoFaCTS functions similarly to studying using flashcards. Instead of the student having to make individual flashcards, choose the most important content to put on these flashcards, and decide the order in which to practice the cards, MoFaCTS takes care of those processes. MoFaCTS uses artificial intelligence (AI) to decide which “card,” or concept, you should practice next. This decision is made based on a number of factors, such as your previous correct and incorrect answers, or time and repetitions since you have seen a concept. The system also aims to balance difficulty during a practice session so that practice is neither too hard nor too easy. Students will find that questions or cards answered incorrectly will appear more frequently than concepts answered correctly. Those answered correctly will appear occasionally to ensure that the student remembers the answer and those answered incorrectly will appear more often until the system decides the student has learned the concept. The goal is to have the student perform at roughly 70% accuracy. At 70% accuracy, the student is answering enough questions correctly to continue progressing, but is still being challenged by the questions. After each question answered, the system adapts to maintain the 70% accuracy rate.
MoFaCTS, the Mobile Fact and Concept Training System, is an adaptive instructional system (AIS) based on the chunk theory that assumes learning chunks of information requires multiple trials. The main use of MoFaCTS is to help students learn concepts or facts. MoFaCTS runs in a web browser and is flexible enough for instructors to create the content that best suits their needs. The system is able to present multiple types of trials, such as multiple choice or cloze (fill in the blank), as well as present audio, video, or image stimuli. MoFaCTS can provide immediate feedback on incorrect answers. MoFaCTS uses data from the student’s time in the system to continuously update the algorithm that selects the optimal trial to present next. Data taken into consideration when updating the algorithm includes responses (correct and incorrect), response time, spacing, and forgetting. MoFaCTS also saves progress from previous sessions so that the student can pick up where they left off without having to begin the practice over again. Overall, the system is dynamic and flexible enough to handle both complex and simple circumstances and to fit the needs of experiments and classrooms alike.

Student’s progress report
The progress report shows the student data in real time about their performance on a specific unit within MoFaCTS. Basic data shown is percentage correct, a count of trials completed, and time spent within the session. If a student has practiced the same trial multiple times, correctness on those repetitions will also be shown. The graph in the progress report shows an up to date correctness estimate of each trial practiced. If the student hovers their mouse over a particular bar on the graph, it will show the name of that trial and the percentage correct estimated for that trial. By looking at the progress report, the student can see how much of the content has been presented already, and which “cards” the system thinks the student has mastered.





Example practice

Example of basic cloze (fill in the blank) practice with feedback after an incorrect answer.


Example of a multimedia stimuli including both text and a corresponding image.


Example of an image stimuli.


Example of multiple choice trial.


Example of multiple choice trial collecting demographic information.

Issue Reporting
Anytime there is an issue or glitch in the system, the user has the ability to report that issue to the coding team. In the top right hand corner of the screen, the user will see a button that says “Report Error.” Clicking that button prompts a text box to open where the user can explain the error they experienced. The typed message will be sent to the coding team for further investigation and eventual solution.

Types of testing
	MoFaCTS allows for two main types of testing - multiple choice and short answer. Multiple choice trials can appear as standard multiple choice questions or true/false questions, or can be used to collect demographic information from the user. In multiple choice trials, the system displays two or more answer choices in a random order. If the question is answered incorrectly, feedback can be provided and the correct answer will be shown for a certain amount of time as specified by the tdf. In the case of multiple choice questions used to collect demographics, no feedback is shown as there is no correct or incorrect answer. Short answer trials are typically cloze questions, commonly known as fill in the blank sentences. The process of short answer trials is more complex as the system must now account for synonyms, spelling errors, and an overall greater amount of variability in the responses. However, the system can respond to incorrect answers in manners tailored to those specific errors. 



Types of feedback
	Feedback within MoFaCTS can vary depending on its level of complexity. The simplest form of feedback on an incorrect answer is providing the user with the correct answer for a specific amount of time as defined in the corresponding tdf. More complex feedback can provide explanations tailored specifically to the incorrect answer given. Refutations are a more recent addition to the system and serve to explain why the correct answer is correct in comparison to the incorrect answer given by the student.
TTS Feedback
You can enable text-to-speech feedback in two different ways: by clicking “Feedback only” or “All” as shown below. 

As the name suggests, when “Feedback only” is selected, only the feedback system will have audio outputs. When “All” is selected, each question within the chapter will be read out loud along with the corresponding feedback once you enter your answer. 
Speech Recognition
	MoFaCTS allows students to answer questions and navigate through chapters using voice alone. To begin, navigate to your MoFACTS profile page. At the top of your screen, you will see an option to turn on/off speech recognition as shown below. 


If this is your first time using speech recognition, you will first need to set up an API key. To do this login to your Google account and navigate to your Google API credentials page. 


Select the “Create Credentials” tab and click on “API Key” as shown below. 

Copy your API key and return to your MoFACTS profile page. Make sure that speech recognition is turned on and click on the “Set up API Key” button. 

The system will then prompt you to enter your API key as shown below. 

Paste in your created API key and click “Save changes”. Once complete, speech recognition is now fully enabled.

To use the speech recognition system, select a practice module and audibly say what you think is the correct answer to the given question. The system will then inform you that it’s processing your audio input. Once complete, it will tell you whether you were right or wrong and then automatically move to the next question. 


Example of system processing speech. 

Teacher Manual
Section added for new IES classroom functions specifically for real teachers (next section is for experimenters or teachers getting into the research).
Impersonating Students
To impersonate a student without affecting the probability calculations, an Administrator or Teacher can select the Impersonate button next to the student’s email address in the User Admin page. To stop impersonating, one must log out of MoFACTs.
Experimenter Manual

Local Install Instructions
Install latest versions of git, vagrant, virtual box, and an IDE like atom
Clone the project from online https://github.com/memphis-iis/mofacts-ies
Basic cloning instructions for Atom https://atom.io/packages/git-clone
Place the settings.json in mofacts-ies/mofacts
Place the certs in mofacts-ies/mofacts/private/certs
Place the glossary in mofacts-ies
Open a command window (in the example I have mofacts-ies2 which contains mofacts-ies which contains mofacts)


Run vagrant up, then vagrant ssh



Go to mofacts directory -  cd mofacts/mofacts, run dos2unix if needed, then ./run_meteor

Got to localhost:3000 in browser…. Use test login only to ensure you aren’t continuing a previous session when you intend to run a new test. New id is required for new test, otherwise old data for id is preloaded.

Training Definition Files (TDFs)
Sample File
{
   "tutor": {
  	"setspec": {
     	"name": "Internal Testing",
     	"lessonname": "Testing Tdf",
     	"userselect": "true",
     	"stimulusfile": "testStim.json",
     	"isModeled": "false",
     	"lfparameter": ".85",
     	"simTimeout": "3500",
     	"simCorrectProb": "0.85",
     	"audioInputEnabled": "true",
     	"prestimulusDisplay": "Prestimulus Display Text"
  	},
  	"unit": [
     	{
        	"unitinstructions": "Here comes the test assessment session",
        	"unitname": "Schedule Unit",
        	"deliveryparams": {
           	"practiceseconds": "1000000",
           	"drill": "7000",
           	"skipstudy": "false",
           	"purestudy": "5000",
           	"reviewstudy": "6000",
           	"correctprompt": "1000",
           	"fontsize": "2",
           	"correctscore": "1",
           	"incorrectscore": "0",
”allowstimulusdropping”: “false”
        	},
        	"assessmentsession": {
           	"conditiontemplatesbygroup": {
              	"groupnames": "A",
              	"clustersrepeated": "1",
              	"templatesrepeated": "1",
              	"group”: "0,t,t,0"
           		},
           	"initialpositions": "A_1",
           	"randomizegroups": "false",
           	"clusterlist": "0-0",
           	"assignrandomclusters": "false"
        	}
     	},
     	{
        	"unitinstructions": "Here comes the testing learning session.",
        	"unitinstructionsquestion": "Did you finish reading the chapter?",
        	"unitname": "Model Unit",
        	"learningsession": {
           	"clusterlist": "1-1",
           	"calculateProbability": "..."
        	},
        	"buttontrial": "false",
        	"buttonorder": "random",
        	"deliveryparams": {
           	"feedbackType": "simple",
           	"practiceseconds": "1000000",
           	"drill": "8000",
           	"purestudy": "16000",
           	"skipstudy": "false",
           	"reviewstudy": "5000",
           	"correctprompt": "1000",
           	"fontsize": "2",
           	"correctscore": "1",
           	"incorrectscore": "0",
           	"falseAnswerLimit": "3",
           	"timeuntilaudio": "2000",
           	"timeuntilaudiofeedback": "500",
           	"prestimulusdisplaytime": "5000"
        	}
     	},
     	{
        	"unitname": "last",
        	"unitinstructions": "You are all done."
     	}
  	]
   }
}
Instruction Prompts and Questions
Before each testing session, instructions may be used to prompt the participant by setting the unitinstructions tag. This will be displayed before the beginning of the testing session. Additionally, the unitinstructionsquestion tag can be used to display a required yes or no question regarding the unit that will not be counted towards unit score, but will influence the prediction of the AI. For example: “Did you read all of chapter 8?”. 
Enabling/Disabling Speech Recognition and Text-to-Speech
Within the setspec tag at the beginning of each TDF module, you can enable/disable various types of audio/speech recognition features. This section gives a brief overview of the available options.

Note: These options are only required in experiment mode. For normal usage, the student can set them directly on their profile page.
API Keys

Before any audio/speech options can take effect, you first must copy and paste your Google API key within the tags above. Once complete, place the tags inside of the "setspec" tag at the beginning of the desired TDF module.
audioInputEnabled

The audioInputEnabled tag is required if you wish to enable speech recognition. To enable, place the tag above within setspec. And to disable, simply remove. 
audioInputSensitivity

The audiInputSensitivity has a default value of 20 and is not required for speech recognition to work. Varying it could potentially improve speech-to-text accuracy. Its value can vary between 0 and 60. 
enableAudioPromptAndFeedback

This tag is required to allow the text-to-speech system to audibly read questions and feedback. As with enableInputAudio, you can enable this by placing the tag above within setspec. To disable, delete the tag. 

audioPromptSpeakingRate

The audioPromptSpeakingRate tag adjusts how fast the text-to-speech system speaks. This value can range between 0 and 2. With 0 being a very slow voice and 2 being very fast. The default value is 1. 
Out of Grammar Speech Inputs and Feedback

The system can ignore out of grammar responses (random speech that does not apply to the answer). If you wish to not ignore these items, input “true inside the speechIgnoreOutOfGrammarResponses tag. Otherwise, when the system detects an out of grammar response, it will display to the student the text within the “speechOutOfGrammarFeedback” tag.
Display Parameters
prestimulusDisplay

The prestimulusDisplay tag sets a string to display for prestimulusdisplaytime milliseconds before proceeding to the main stimulus display.
prestimulusdisplaytime

The prestimulusdisplaytime tag adjusts how long to display prestimulusDisplay in milliseconds.
timeuntilaudio

The timeuntilaudio tag sets how long to delay in milliseconds before playing the audio for the main stimulus display. Note this doesn’t delay the main stimulus display.
timeuntilaudiofeedback

The timeuntilaudiofeedback tag sets how long to delay in milliseconds before playing the audio for the main stimulus display feedback. Note this doesn’t delay beginning the next stimulus.

numButtonListImageColumns

The numButtonListImageColumns tag sets how many columns to divide up the buttonList into when it is image responses.
Delivery Parameters
feedbackType 

One of “simple”, “refutational”, “dialogue”.  This determines the type of feedback given.  Refutational does a simple concept definition lookup from the json specified at the path in settings.json -> definitionalFeedbackDataLocation. Dialogue initiates a conversational prompt.
allowfeedbackTypeSelect

Enables the user to select one of the three feedback types. During feedback type selection the system will first default to the user’s last choice per TDF, if that is not set then it will default to the feedback type specified in the TDF file in feedbackType. If both are not set then it will default to simple.
scoringEnabled

One of “true”, “false”.  Turns on/off score keeping and score presentation for a unit.
autostopTranscriptionAttemptLimit

Positive integer indicating the max number of times to attempt a speech to text transcription before forcing the experiment to move on (with a wrong answer).
checkOtherAnswers
One of “true”, “false”.  Enables/disables double checking user answers against answers for stimuli other than the current one to fine tune answer correctness algorithm.
allowstimulusdropping
One of “true”, “false”.  Enables/disables user reporting question as incorrect. If “true” button appears in trial allowing the user to report a question. Defaults to “false” if not specified.
Button Trials
Unit -> buttontrial
One of “true”, “false”.  Turns on button trials

Unit -> buttonorder
One of “fixed”, “random”.  Randomizes button order if set to random.
Unit -> buttonoptions
Comprehensive list of all potential button options (comma separated) for this unit, overrides whatever is in actual stim file.
deliveryParams -> falseAnswerLimit
Max number of wrong answers to display as options.
Images
In button trials where responseType == "image" the responses are interpreted as image paths and feedback is presented as an image.

Learning Session Parameters
maxTrials 
Integer from 1 - infinity.  After the given number of trials have been completed, the unit will count as finished.  This is in addition to timed limits on learning sessions.
Note: currently only in mofacts3 branch

Stimulus Files

{
   "setspec": {
           "clusters": [
               {
                   "stims": [
                       {
                           "response": {
                               "correctResponse": "correct",
                               "incorrectResponses": [
                                   "wrong 1",
                                   "wrong 2",
                                   "wrong 3"
                               ]
                           },
                           "display": {
                               "clozeText": "Each deal consists of two parts – the __________, where the four players bid in a clockwise rotation describing their hands, the play, where the side that wins the bidding __________ tries to take the tricks necessary to fulfill their contract and scoring.",
                               "text":"",
                               "audioSrc":"sounds/music2/1.mp3",
                               "imgSrc":"images/TNplants/6151_IMG00198.JPG",
                               "videoSrc":"https://bart.binarydolphin.com/shortfriends.webm"
                           },
		   "alternateDisplays": [
                               {
                                   "clozeText": "Alt 0 ____ here"
                               }
                           ],
   "parameter": "-0.479299999999998"
                       }
                   ]
               }
           ]
       }
}

clozeText and text are mutually exclusive.  Any other combination of display tags are displayed/played simultaneously.

Learning Sessions

Assessment Sessions
An Assessment Session portion of a TDF is a uniquely tailored set of unit “rules” that defines the encoding of the schedule creation process.  Each tag in the document binds a value to be sequentially processed by the Assessment Session’s corresponding Java class.  TDF documents made before the writing of this manual will need to have some tag names updated to match those found here.  Previous tag names can be found in the example under each entry.

Group Names										

Contains single-character group names for each set of templates A to K (e.g. A, B, C, … K).

ex. <groupnames>A B C</groupnames>
Three groups labeled A, B, and C.

Clusters Repeated	

Contained integers determine the number of times a cluster will repeat in a template.							        
ex. <clustersrepeated>1 3 3</clustersrepeated> *Previously <grouptemplatesizes>
Clusters will be displayed once in group A, repeated three times in both groups B and C

Templates Repeated

Contained integers determine the number of times a template will repeat.

ex. <templatesrepeated>2 2 2</templatesrepeated> *Previously <grouptemplatenum>
Groups A, B, and C will all be presented twice.

Group

Used to edit individual templates, to configure which stimulus will be used (or whether the stimulus selected will be random), forwards or backwards processing (recently deprecated), the type of session (assessment, test, etc.) and the position of the group in a schedule.  The arrangement of group options correspond directly to the initial positions, like so:

( a )     ( b )    ( c )   ( d )    ( e )    ( f )
0,f,t,0 0,f,t,0 0,f,t,0 0,f,t,1 0,f,t,1 0,f,t,1

( a )  ( b )  ( c )  ( d )( e ) ( f )
A_1  A_2  A_3  A_1 A_2 A_3





Note that when A_1 occurs a second time in the initial positions, the 4th parameter of the corresponding group is 1.  The following B_1 and C_1 groups are also in the “first” position (since the positions are indexed beginning at zero).  

ex. 0,f,t,8
Stimulus in the 0th position of the cluster will be used, test session, 8th position in group arrangement (remember that the index begins at 0, so visually the group will be in the 9th position)

Initial Positions

An initial, visual arrangement of each group index.

ex.
<initialpositions> *Previously <conditionpositionsbygroup>
	A_1 A_2 A_1
	B_1 B_2 B_1
	C_1 C_2 C_1
</initialpositions>

Each template of a new index is in the 0th position.  In this example, the second A_1, B_1, and C_1 are all indexed at position 2 of 0-2.  A_2, B_2, and C_2 are in the 0th position, since they occur for a first and only one time.

Randomize Groups

Boolean value that determines randomization within a group name.

ex. <randomizegroups>true</randomizegroups> *Previously <randomizeconditionsbygroup>

Cluster List

Clusters to be used by groups.

ex. <clusterlist>0-7</clusterlist> 
If there are 10 clusters, only 0-7 will be used

Assign Random Clusters

Boolean value that determines if clusters are to be randomly assigned to groups.

ex. <assignrandomclusters>false</assignrandomclusters>

Permute Final Result

ex. <permutefinalresult>0-10</permutefinalresult>
or
<permutefinalresult>0-3 4-7 8-10</permutefinalresult>
Both of the above are acceptable forms, the latter being the format for partitioned permutations



Multiple Choice Coding 




Using HTML in Stimuli

	MoFaCTS runs in HTML5, which gives the system a wide array of capabilities. The HTML coding can be used to alter the appearance of trials by bolding or italicizing text as well as to add images to the trials. This specific function of MoFaCTS allows the system to adapt to multimedia trials containing both images and text. See the example below for further explanation.


The screenshot above corresponds to the below coding.

<cluster>
        <displayType>Cloze</displayType>
        <display><![CDATA[The __________ result from a repeating pattern of units called <b>sarcomeres</b> within each muscle fiber.<br><img src="/images/AP/AP9/sarcoplasm.jpg">]]></display>
        <display><![CDATA[The striations result from a repeating pattern of units called __________ within each muscle fiber<br><img src="/images/AP/AP9/sarcoplasm.jpg">]]></display>
        <response>sarcoplasm</response>
        <response>myofibrils fig</response>
        <parameter>0,.7</parameter>
        <parameter>0,.7</parameter>
        <tags>
          <weightGroup>21</weightGroup>
          <orderGroup>1</orderGroup>
          <corefClusters>1</corefClusters>
          <corefClusterTotalWeight>10</corefClusterTotalWeight>
          <corefClusterBackwardWeight>2</corefClusterBackwardWeight>
          <corefClusterForwardWeight>7</corefClusterForwardWeight>
          <rootDistance>2</rootDistance>
          <startDistance>0</startDistance>
        </tags>
        <tags>
          <weightGroup>21</weightGroup>
          <orderGroup>1</orderGroup>
          <semanticRole>ARG2</semanticRole>
          <rootDistance>4</rootDistance>
          <startDistance>10</startDistance>
        </tags>
      </cluster>


In the cluster above, the initial coding <![CDATA[ indicates that basic HTML functions can now be used within the cluster. In the second sentence, the word sarcomeres is bolded in the trial by inserting the appropriate HTML tags before and after the word (<b>sarcomeres</b>). This particular cluster also has an image associated with it, as seen above, which is referenced by the <img src="/images/AP/AP9/sarcomeres.jpg"> at the end of each sentence. The image tag refers to the image’s specific location in the file directory of the MoFaCTS program. The image tag could be placed before the cloze text to show the image at the top of the screen.


Impersonating Students
To impersonate a student without affecting the probability calculations, an Administrator or Teacher can select the Impersonate button next to the student’s email address in the User Admin page. To stop impersonating, one must log out of MoFACTs.

Administrator’s Manual

Database queries

db.getCollection('loginTimes').find({},{_id:false,timestamp:true})

Example settings.json file:

{
  "prod":true,
  "definitionalFeedbackDataLocation":"/path/to/glossary-machine-dictionary-tagged.json",
  "ROOT_URL":"https://<your site>",
  "MAIL_URL":"smtp://<location>",
  "logNotice": "PRODUCTION CONFIG",
  "google": {
	"clientId": "<redacted>",
	"secret": "<redacted>"
  },
  "owner": "example1@gmail.com",
  "initRoles": {
	"admins": ["example1@gmail.com","example2@gmail.com"],
	"teachers": ["example3@gmail.com"]
  },
  "protectionKey": "<numbers/letters>",
  "debug":true
}

MAIL_URL - smtp endpoint for sending out error reports to admin users

Impersonating Students
To impersonate a student without affecting the probability calculations, an Administrator or Teacher can select the Impersonate button next to the student’s email address in the User Admin page. To stop impersonating, one must log out of MoFACTs.

Programmers Manual


Checkout Procedure Specification
This is a checklist for basic functions that must work before pushing to production.

Main user session scenario activities
Home button
Returns to role activity list
Login
Gmail
SSO
Experiment
Test user local
TDF Practice +
Button selection of allowed TDF files
All tdf begin with preliminary definition of stimuli, TTS, speech recognition, initial shuffling of clusters, initially shuffling of clusters by subset (swapping), prestimulus (intertrial) duration, and mode of feedback: simple, explanatory or dialogue
Explanatory feedback uses glossary for each tdf to trigger customized feedback (it is a subtype for the Drill trials)
Dialogue feedback calls AO’s code then returns to the problem selection loop (it is a subtype for the Drill trials)
TDF has a fixed order sequence of n units
Stimuli files
Used to populate trials for TDF
Hierarchical, i.e. Clusters contain Stimuli, which have subparts
Support text (and subtype cloze), image, sound, video, in combinations
Cloze items provide knockout of the response in the text string using underscores
All instances of response in sentence are removed for underlines/hints with the same pattern
Hints are underlined
Each missing syllable of each word gets 4 underline characters in the case of hints
Item level parameter set for use by learning session units
Button option list for multiple choice
Information on the features of the stimuli for use by learning sessions
Instructional units (i.e. no trials are given, other types are practice units)
HTML text for specific durations (reading unit) or until continue
Simple image and continue button
Learning and Assessment session deliver trials according to certain guidelines
Delivery of items should be centered on the screen
Multipart stimuli have fixed screen positions
Learning session units
Always a variety of drill
Can be configured for buttons in stimuli and unit specification
Based on a model that is included in the tdf as javascript
Model produces a probability and a number of hints to be given
Requires a data object with all the students prior practice with the tdf over multiple prior sessions
Selection function is used to pick items according to stimuli parameters
thresholdCeiling is main version
Stimulus file contains additional parameters that may be applied to model
Typically such practice is neverending
A threshold for completion is also available, or a min max threshold
All data is recorded regarding what and when stimuli are recorded (or can be inferred easily from other values)
Correctness, time, latency of events, student response, stimulus, tdf, student id, item id, cluster id, and features
Assessment session units
These units are before or after learning sessions, and involve a planned sequence
A set of clusters is specified
The clusters are assigned to groups of templates of a particular length
E.g. 5 groups each with 3 templates each involving 4 repetitions: this would require 15 clusters
Each repetition for each group specifies a repetition
1st position specifies an item in the cluster or r or z
2nd position specifies fill-in (simple text) response or button matrix
3rd position specifies the trial type d,t,s,f
Can be configured for buttons in stimuli and unit specification
Trial time values set in deliveryparams
4th position specifies the sequence position of that repetition from 0 for the 1st repetition
Groups are sequenced into “initial positions”
Initial positions are made final after permuting (or not) with sequential subsets
Long-term timer units
Allow randomization into different durations until recall email sent through Turk
Practice units have delivery parameters
Event durations set in delivery parameters
Stimuli can be lagged from trial presentation start to allow for attention shift (not counted in other durations) which results in prestimulusdisplay
Pure study duration set for study and familiarization trials
Drill timeout duration (applies to Tests also)
Review time
Skip study (allowing student to choose review or study or familiarization time)
Correctness feedback scoring controlled in delivery parameters (cannot be turned off currently?)
Practice units can be set to use buttons or text responses with enter key
Assessment practice units allow mixed response types


Progress report
This lists time spent, trials completed, percent correct, a learning curve chart, and reports on each item with tooltips
All this is scoped for the current tdf, unless scope is changed by the student
Time spent is total clock time, or very close.
Ideally it does not include continue button time, but does include drill, review and dialogue. Since this is a progress report and not a test report, it does not include any pure assessment times (test trials without feedback)
Error report
Provides simple session info (non trackable info) and a message from the user to the developers
Logout
Main teacher scenario activities
Login
Gmail
SSO controlling login (Southwest teacher IES logins)
Class Edit
Name class & add students
Content Generation
Either from preexisting template file or pasted text
Templates uploaded manually
If pasted, after wait time, cloze are presented
Cloze show sentence and fill in in separate cols (also priority score if AO stimuli with such score)
Allow sorting
Allow deletion
Allow editing
Saving finalizes content with a name allowing assignment to classes
Chapter Assignments
Content finalized is assigned to classes
Instructor Reporting
Teacher specifies scope of report
Student results in table with trials, percent correct and time in minutes
Same record as student sees available by click on ID, with overlay of class average performance
Main experimenter scenario activities
Special tdf tag allows no password login for experiments
Goes straight to practice without rest of system
Use of no password login with Amazon Turk configuration allows Turk integration
Mechanical Turk
Turk teacher interface allows payment of HIT and bonusing (according to tdf figure)
AWS User Profile Data
Allows input
Download User Log Data
Student actions
For each TDF
Teacher actions (not DataShop)
Content and File Uploading
Xml tdfs
JSON stim files
Public directory media files
Main admin scenario activities 
Show Disabled TDFs +
Interface for hiding tdfs that should not be public
User Admin
Interface for changing user roles either to teacher or admin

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
	Dialogue should not switch screens...
		






	
