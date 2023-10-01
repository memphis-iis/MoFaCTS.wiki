- [Training/Tutor Definition File (TDF)](#training-tutor-definition-file--tdf-)
  * [setspec](#setspec)
  * [unit](#unit)
  * [deliveryparams](#deliveryparams)
  * [learningsession](#learningsession)
  * [assessmentsession](#assessmentsession)
- [Stimulus Files](#stimulus-files)
  * [setspec](#setspec-1)
  * [Using the content generation](#using-the-content-generation)
  * [Images](#images)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

To setup some content for students, yourself, or someone else, you must create 2 files, a TDF and a stimulus file. It is usually best to download an example from the server (all demo files are free to download) and build from there. 

# Training/Tutor Definition File (TDF)

The file has a JSON structure and the required first grouping is the "setspec":

## setspec
All TDFs contain a setspec tag defining the setup for the module, which applies to all units.
       
| Fields | Default | Explanation | Reqd |
|--------|---------|------------|----------|
| name |n/a  |Short name| yes
| lessonname | n/a |Full name, punctuated as needed
| userselect | False | True indicates the tdf should be displayed on the main profile page
| stimulusfile | na  | Filename for corresponding stimulus list for tdf
| lfparameter | 1  | set from 0 to 1 which indicates the percentage of the response characters for string responses that need to be correct. For example if the response is feemure and the answer is femur, the edit distance is 2, and the max length is 7 for the 2 words, so that mean score is 5/7 correct, and the item will be marked wrong if the lfparameter is grater than .714. The logic is that the lf parameter is the % of the word you must get correct to be marked close enough.
| simTimeout | integer >0 | How many milliseconds simulation takes per simulated test
| simCorrectProb | range from 0 to 1 | Chance that each simulated trial is correctly responded to
| speechAPIKey | n/a | Google SR API key, only applicable for experiments and classes, for other logins, key must be entered
| audioInputEnabled | False | Whether SR is available |no
| audioInputSensitivity |  | Setting for microphone gain. Has a default value of 20. Varying it could potentially improve speech-to-text accuracy. Its value can vary between 0 and 60. | no
| speechIgnoreOutOf GrammarResponses | True | Boolean, whether to ignore and force users to try again if we transcribe a response not within the answer set of a tdf while using speech to text. autostopTranscriptionAttemptLimit controls how many times this is attempted for unit in delivery params.
| speechOutOf GrammarFeedback | "Not a possible response." | Message to display if an answer not in the answer set is transcribed from speech recognition in the case that speechIgnoreOutOfGrammarResponses is set to true
| enableAudio PromptAndFeedback |False| Boolean to enable/disable text to speech | no
| audioPrompt SpeakingRate | 1 |Value from 0.1 to 2 for the speed of text to speech. Acts as percentage relative to 1
| textToSpeechAPIKey |n/a  | Google TTS API key, only applicable for experiments and classes, for other logins, key must be entered
| shuffleclusters |n/a  | Allows shuffling within groups of n clusters, specified as x-y, each of which is shuffled as a unit, and replaced in the sequence. ranges may overlap as process is 1 by 1
| experimentTarget |n/a  | location of no login link for tdf directly for experiments. Format is mofacts.optimallearning.org/experiment/experimentTarget 
| swapclusters | n/a | Allows shuffling of groups of clusters, the n groups are shuffled, as specified by non-overlapping ranges. Shuffling the n groups occurs simultaneously. e.g. 0-3 4-6 7-9 indicates  3 groups and can result in 6 possible orders, groups 1,2,3; groups 1,3,2; 2,1,3; 2,3,1; 3,1,2; 3,2,1
| randomizedDelivery |n/a  | This is the count for how many retention interval conditions the tdf contains. It requires a unit of the tdf to have retention interval marks equal to the count in a unit as follows: <br>deliveryparams><br>&nbsp;&nbsp;lockoutminutes># of minutes here</lockoutminutes><br></deliveryparams>
| prestimulusDisplay |n/a | String for the intertrial prompt before each trial (duration specificied in delivery params) 
| progressReporterparams | Array [0.7,30,60,30,90,60] | OptimumDifficulty, amount of trials to use as history for difficulty, minimum trials to display mastery rate, amount of trials to use as history for mastery rate, minimum trials to display estimated mastery duration, amount of trials to use as history for mastery time estimate. The Items Mastered Graph will display total items introduced over all trials, not limited to trials in history. | no |     
| disableProgressReport | false | This paramenter when set to true disables the student progress report | no|



Example:
```json
		{"setspec": {
			"lessonname": "Chapter 9",
			"userselect": "true",
			"stimulusfile": "ch9.10.selected-cloze.json",
			"lfparameter": ".85",
			"audioInputEnabled": "true",
			"audioInputSensitivity": "15",
			"speechIgnoreOutOfGrammarResponses": "false",
			"speechOutOfGrammarFeedback": "Please try again",
			"enableAudioPromptAndFeedback": "true",
			"audioPromptSpeakingRate": "1",
			"textToSpeechAPIKey": "AIzaSyAjxoQ8qRAw88SI2H3F97TT7bPyOhxz-B0",
			"speechAPIKey": "AIzaSyAjxoQ8qRAw88SI2H3F97TT7bPyOhxz-B0",
			"alternateImageFiltering": "true",
			"tags" : ["Anatomy and Physiology","A & P","Holes"],
			"progressReporterParams": [0.8,30,60,30,90,60],
			"tips": [
				"<ul>\r\n Sometimes, you will be given the first part of the keyword as a hint; you may type either&nbsp;the entire keyword or the remaining part of the keyword as your answer.\r\n </ul>\r\n <p><img title=\"\" src=\"cropped 4.png\" alt=\"\" /><img title=\"\" src=\"cropped 3.png\" alt=\"\" /></p>",
				"<ul>\r\n You can change the settings so that the computer reads the question out loud to you; you can adjust the speed of the computer reading out loud by changing the speed from Normal to 1.25 or higher (faster)&nbsp;or to 0.75 or lower (slower)\r\n </ul>\r\n <p><img title=\"\" src=\"cropped 2.png\" alt=\"\" /></p>",
				"<ul>\r\n Click on the Progress button to see how completely you have covered the material.\r\n </ul>\r\n <p><img title=\"\" src=\"cropped 5.png\" alt=\"\" /></p>\r\n <p><img title=\"\" src=\"cropped 6.png\" alt=\"\" /></p>",
				"<ul>\r\n There is a timer on each question; this timer is for your benefit so you don't waste time if you can't recall. Remember that this is not a test, and it is okay to get questions wrong! When your answer is wrong, the system will wait before it gives you a new question, so you can read the feedback before continuing. \r\n </ul>\r\n <p><img title=\"\" src=\"cropped 1.png\" alt=\"\" /></p>",
				"<ul>\r\n If you have any problems, click on the Report Error&nbsp;button; this will automatically send the programmers and project lead an email about your issue\r\n </ul>\r\n <p><img title=\"\" src=\"cropped 7.png\" alt=\"\" /></p>"
			]
		}}
```
 
## unit

A TDF is a sequence of "units" following the setspec. Units have the following fields
        
| Fields | Default | Explanation |
|--------|---------|------------|
| unitname | n/a | For tracking of data
| unitinstructions |n/a  | Displayed with continue button
| buttonorder | fixed | Fixed or random order of the buttons for all trials for this unit (avoids hardcoding in stimuli)
| deliveryparams | n/a | Set of values described below related to content delivery
| buttontrial | False | Whether the trials are displayed on the button interface if it is a learning session
| assessmentsession | n/a  | Set of values describing unit if it is a designed pattern of trials (not optimization), this is one of two current fundamental types of units.
| learningsession |n/a  | Set of values describing control by a selection algorithm, the other fundamental type of unit.
| buttonOptions |n/a  | If option for buttontrial is true, this is a comma delimited list of possible options
| instructionminseconds | 0 | This is the mininmum time the student may may view the instructions (to better ensure reading)
| instructionmaxseconds | 0 (which implies no maximuum) | This is the maximuum time the student may may view the instructions (to standardize instruction)
| turkemailsubject | n/a  | Subject heading for the Amazon Turk message that reminds students to come back to practice the susequent unit later.
| turkemail |n/a  | Contents of email
| turkbonus |n/a  | Amount of the Amazon Turk bonus triggered if unit is reached
| picture |n/a  | image presented with the unit instructions
     
## deliveryparams
"deliveryparams" is designated within each unit if it gives practices or quiz items of some type.
        
| Fields | Default | Explanation |
|--------|---------|------------|
| showhistory | false| enables scrolling history during practice
| forceCorrection | false| forces the student to type the correct response after feedback
| scoringEnabled | isLearningSession| enables or disables scoring in learningsession>
| purestudy | 0| time in ms the system presents the [**item**](#itemDef) when it is a study only trial
| initialview | 0| see TwoPartStim.json and TwoPartOptim.xml, allows 2 stimuli parts for an [**item**](#itemDef), the first of which is shown for initialview ms
| drill | 0| time in ms the system waits before timeout, resets for each keypress to prevent timeouts during responding
| reviewstudy | 0| time in ms the system presents the [**item**](#itemDef) after failure in a drill
| correctprompt | 0| time in ms the system presents the "you got it right" message for the correct response, this is the delay after a correct response before the next trial begins
| skipstudy | false| if true study trials can be skipped by pressing the spacebar
| lockoutminutes | 0| the number of minutes that must be waited before the system allows the student to proceed, at which point the turkemail is triggered if present; may occur multiple times as triggered by randomizedDelivery option in setspec>
| fontsize | 3| CSS font size (second part of a tag that is one of h1-h6)
| numButtonListImageColumns | 2| if using buttonimages, this is how many columns to display
| correctscore | 1| amount score increases for correct response
| incorrectscore | 0| amount score decreases for incorrect response
| practiceseconds | 0| the duration of practice for a learningsession>, the time after instructions during the unit
| autostopTimeoutThreshold | 0| number of sequential trials that have timed out that triggers return to module select screen
| autostopTranscriptionAttemptLimit | 3| try to transcribe a response this many times before giving up and forcing a default answer (first button in button trial or FORCEDINCORRECT for text input)
| timeuntilaudio | 0| pause before audio plays before study, drill, or test trials
| timeuntilaudiofeedback | 0| pause before feedback (review study) audio plays
| prestimulusdisplaytime | 0| duration of the prestimulusDisplay that is defined in the setspec in ms
| forcecorrectprompt | ''| if forceCorrection>==true then this is the prompt given to the student
| forcecorrecttimeout | 0| If forceCorrection>==true then this is the duration before timeout (works like drill timer)
| studyFirst | false| if in learningsession give a study trial instead of drill the first time for each [**item**](#itemDef)
| checkOtherAnswers | false| when true this will cause it to do check if the response exactly matches other in set resposes (in case responses are similar you need this), and mark it incorrect even if it close match to the orginal (within lfparameter threshold)
| feedbackType | simple | Simple (feeedback that presents just the correct response the student was expected to type) is available for all practice, and refutational (feedback that disambiguates the student incorrect response from the correct response, pregenerated with Andrew Olney's plugin) and dialogue (a short chat about the confusion shown by the student's incorrect response, also from Olney subsystems) are possible for cloze.
| allowFeedbackTypeSelect | false| This allows users to set the feedbackType above by selecting an option on profile (note they could still choose one and it would be ignored if not set to true)
| falseAnswerLimit | 9999999     | The number of incorrect responses provided for each button trial from incorrectResponses array in [**item**](#itemDef)s or buttonOptions in unit declaration.  This can be used to select a subset of button options basically.  
add deliveryParam resetStudentPerformance to any unit where you want the user's displayed progress to be reset.historical data is preserved.
| allowstimulusdropping | "false" | One of “true”, “false”.  Enables/disables user reporting question as incorrect. If “true” button appears in trial allowing the user to report a question.
|intertrialmessage||
allowuserdelayaudioplayback| false | allows user to select when they want to hear the audio file for a trial pre and post trial. 
|practicetimer|? |for practice time check in learningsessions default is to use the data logs to query for the time practicing setting it to clock-based will use the same timer as displayminseconds for if practice has completed. 
|maxTrials| |Integer from 1 - infinity.  After the given number of trials have been completed, the unit will count as finished.  This is in addition to timed limits on learning sessions. ? Note: currently only in mofacts3 branch


# Stimulus Files
An example stimulus file can be found [here](https://github.com/memphis-iis/mofacts-ies/blob/b3c6634e1d7a5cc88f0c71ea45a8c184e2a79ee0/mofacts/private/stims/exampleStim.json)


## setspec

Stimulus files should be generated using the format of one of the example files. "stims" field indicates a cluster of related stimuli (1 or more). A selection of clusters of items are specified as the "clusterlist", e.g., 0-5 to specify the first 6 groups. All items of each cluster are used for learningsessions and may be specified in the sequence for assessment sessions.


Example of 2 stimuli clusters, one cloze (but essentially just text) and one image based.
```json
{{
  "setspec": {
    "clusters": [
      {
        "stims": [
          {
            "display": {
              "imgSrc": "Masala-dosa-WS.jpg"
            },
            "response": {
              "correctResponse": "Masala Dosa"
            }
          },
          {
            "display": {
              "clozeText": "Thin crispy pancake made from fermented rice and lentils, filled with spiced potato mixture"
            },
            "response": {
              "correctResponse": "Masala Dosa"
            }
          }
        ]
      },
      {
        "stims": [
          {
            "display": {
              "imgSrc": "Idli-chuntey-WS.jpg"
            },
            "response": {
              "correctResponse": "Idli"
            }
          },
          {
            "display": {
              "clozeText": "Steamed cake made from fermented rice and black lentils"
            },
            "response": {
              "correctResponse": "Idli"
            }
          }
        ]
      },
      {
        "stims": [
          {
            "display": {
              "imgSrc": "Khatta-vada-WS.jpg"
            },
            "response": {
              "correctResponse": "Vada"
            }
          },
          {
            "display": {
              "clozeText": "Deep-fried snack made from lentil or flour dough"
            },
            "response": {
              "correctResponse": "Vada"
            }
          }
       ]}
    ]
  }
}}
```

## Using the content generation

For content generation, our cloze generation algorithm can be used to make content from text. Enter the text, indicate the compression level (amount of sentences chosen for cloze items), and you will be emailed when the content is generated. This is another way to produce example files, but only produces examples of the cloze type. Described here https://github.com/memphis-iis/mofacts-ies/wiki#Content-Generation

## Images
In button trials where responseType == "image" the responses are interpreted as image paths and feedback is presented as an image.


---