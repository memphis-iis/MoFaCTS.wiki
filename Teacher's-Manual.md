# Local Install Instructions
-Install latest versions of git, vagrant, virtual box, and an IDE like atom
-Clone the project from online https://github.com/memphis-iis/mofacts-ies
-Basic cloning instructions for Atom https://atom.io/packages/git-clone
-Place the settings.json in mofacts-ies/mofacts
-Place the certs in mo#Training Definition Files (TDFs)
##Sample File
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
}facts-ies/mofacts/private/certs
-Place the glossary in mofacts-ies
-Open a command window (in the example I have mofacts-ies2 which contains mofacts-ies which contains mofacts)
-Run vagrant up, then vagrant ssh
-Go to mofacts directory -  cd mofacts/mofacts, run dos2unix if needed, then ./run_meteor
-Got to localhost:3000 in browser…. Use test login only to ensure you aren’t continuing a previous session when you intend to run a new test. -New id is required for new test, otherwise old data for id is preloaded.

# Example Training Definition File (TDF)
Add TDF Example Here

## Instruction Prompts and Questions
Before each testing session, instructions may be used to prompt the participant by setting the unitinstructions tag. This will be displayed before the beginning of the testing session. Additionally, the unitinstructionsquestion tag can be used to display a required yes or no question regarding the unit that will not be counted towards unit score, but will influence the prediction of the AI. For example: “Did you read all of chapter 8?”. 
Enabling/Disabling Speech Recognition and Text-to-Speech
Within the setspec tag at the beginning of each TDF module, you can enable/disable various types of audio/speech recognition features. This section gives a brief overview of the available options.

Note: These options are only required in experiment mode. For normal usage, the student can set them directly on their profile page.
API Keys

Before any audio/speech options can take effect, you first must copy and paste your Google API key within the tags above. Once complete, place the tags inside of the "setspec" tag at the beginning of the desired TDF module.

## audioInputEnabled

The audioInputEnabled tag is required if you wish to enable speech recognition. To enable, place the tag above within setspec. And to disable, simply remove. 

## audioInputSensitivity

The audiInputSensitivity has a default value of 20 and is not required for speech recognition to work. Varying it could potentially improve speech-to-text accuracy. Its value can vary between 0 and 60. 
enableAudioPromptAndFeedback

This tag is required to allow the text-to-speech system to audibly read questions and feedback. As with enableInputAudio, you can enable this by placing the tag above within setspec. To disable, delete the tag. 

## audioPromptSpeakingRate

The audioPromptSpeakingRate tag adjusts how fast the text-to-speech system speaks. This value can range between 0 and 2. With 0 being a very slow voice and 2 being very fast. The default value is 1. 
Out of Grammar Speech Inputs and Feedback

The system can ignore out of grammar responses (random speech that does not apply to the answer). If you wish to not ignore these items, input “true inside the speechIgnoreOutOfGrammarResponses tag. Otherwise, when the system detects an out of grammar response, it will display to the student the text within the “speechOutOfGrammarFeedback” tag.
Display Parameters

## prestimulusDisplay

The prestimulusDisplay tag sets a string to display for prestimulusdisplaytime milliseconds before proceeding to the main stimulus display.
## prestimulusdisplaytime

The prestimulusdisplaytime tag adjusts how long to display prestimulusDisplay in milliseconds.
## timeuntilaudio

The timeuntilaudio tag sets how long to delay in milliseconds before playing the audio for the main stimulus display. Note this doesn’t delay the main stimulus display.
## timeuntilaudiofeedback

The timeuntilaudiofeedback tag sets how long to delay in milliseconds before playing the audio for the main stimulus display feedback. Note this doesn’t delay beginning the next stimulus.

## numButtonListImageColumns

The numButtonListImageColumns tag sets how many columns to divide up the buttonList into when it is image responses.
Delivery Parameters
## feedbackType 

One of “simple”, “refutational”, “dialogue”.  This determines the type of feedback given.  Refutational does a simple concept definition lookup from the json specified at the path in settings.json -> definitionalFeedbackDataLocation. Dialogue initiates a conversational prompt.
## allowfeedbackTypeSelect

Enables the user to select one of the three feedback types. During feedback type selection the system will first default to the user’s last choice per TDF, if that is not set then it will default to the feedback type specified in the TDF file in feedbackType. If both are not set then it will default to simple.
## scoringEnabled

One of “true”, “false”.  Turns on/off score keeping and score presentation for a unit.
## autostopTranscriptionAttemptLimit

Positive integer indicating the max number of times to attempt a speech to text transcription before forcing the experiment to move on (with a wrong answer).
## checkOtherAnswers
One of “true”, “false”.  Enables/disables double checking user answers against answers for stimuli other than the current one to fine tune answer correctness algorithm.
## allowstimulusdropping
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

# Learning Session Parameters
maxTrials 
Integer from 1 - infinity.  After the given number of trials have been completed, the unit will count as finished.  This is in addition to timed limits on learning sessions.
Note: currently only in mofacts3 branch

# Stimulus Files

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

# Learning Sessions

## Assessment Sessions
An Assessment Session portion of a TDF is a uniquely tailored set of unit “rules” that defines the encoding of the schedule creation process.  Each tag in the document binds a value to be sequentially processed by the Assessment Session’s corresponding Java class.  TDF documents made before the writing of this manual will need to have some tag names updated to match those found here.  Previous tag names can be found in the example under each entry.

## Group Names                                        

Contains single-character group names for each set of templates A to K (e.g. A, B, C, … K).

ex. <groupnames>A B C</groupnames>
Three groups labeled A, B, and C.

## Clusters Repeated    

Contained integers determine the number of times a cluster will repeat in a template.                                    
ex. <clustersrepeated>1 3 3</clustersrepeated> *Previously <grouptemplatesizes>
Clusters will be displayed once in group A, repeated three times in both groups B and C

## Templates Repeated

Contained integers determine the number of times a template will repeat.

ex. <templatesrepeated>2 2 2</templatesrepeated> *Previously <grouptemplatenum>
Groups A, B, and C will all be presented twice.

## Group

Used to edit individual templates, to configure which stimulus will be used (or whether the stimulus selected will be random), forwards or backwards processing (recently deprecated), the type of session (assessment, test, etc.) and the position of the group in a schedule.  The arrangement of group options correspond directly to the initial positions, like so:

( a )     ( b )    ( c )   ( d )    ( e )    ( f )
0,f,t,0 0,f,t,0 0,f,t,0 0,f,t,1 0,f,t,1 0,f,t,1

( a )  ( b )  ( c )  ( d )( e ) ( f )
A_1  A_2  A_3  A_1 A_2 A_3

Note that when A_1 occurs a second time in the initial positions, the 4th parameter of the corresponding group is 1.  The following B_1 and C_1 groups are also in the “first” position (since the positions are indexed beginning at zero).  

ex. 0,f,t,8
Stimulus in the 0th position of the cluster will be used, test session, 8th position in group arrangement (remember that the index begins at 0, so visually the group will be in the 9th position)

## Initial Positions

An initial, visual arrangement of each group index.

ex.
<initialpositions> *Previously <conditionpositionsbygroup>
    A_1 A_2 A_1
    B_1 B_2 B_1
    C_1 C_2 C_1
</initialpositions>

Each template of a new index is in the 0th position.  In this example, the second A_1, B_1, and C_1 are all indexed at position 2 of 0-2.  A_2, B_2, and C_2 are in the 0th position, since they occur for a first and only one time.

## Randomize Groups

Boolean value that determines randomization within a group name.

ex. <randomizegroups>true</randomizegroups> *Previously <randomizeconditionsbygroup>

## Cluster List

Clusters to be used by groups.

ex. <clusterlist>0-7</clusterlist> 
If there are 10 clusters, only 0-7 will be used

## Assign Random Clusters

Boolean value that determines if clusters are to be randomly assigned to groups.

ex. <assignrandomclusters>false</assignrandomclusters>

Permute Final Result

ex. <permutefinalresult>0-10</permutefinalresult>
or
<permutefinalresult>0-3 4-7 8-10</permutefinalresult>
Both of the above are acceptable forms, the latter being the format for partitioned permutations

## Multiple Choice Coding 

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


## Impersonating Students
To impersonate a student without affecting the probability calculations, an Administrator or Teacher can select the Impersonate button next to the student’s email address in the User Admin page. To stop impersonating, one must log out of MoFACTs.
