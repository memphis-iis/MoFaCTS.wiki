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
|hintsEnabled| true | on upload hints are generated for 3 or more syllable words which provide 1 or 2 syllables of support. The hint levels (0, 1, or 2) produce different predicitions in the computeProbaiblity function for a learning session| no|
| loadbalancing      | n/a | Enables load balancing between experiment conditions. "max" selects the condition from any condition with participant counts lower than the condition with the largest participant count. "min" selects the condition that has the least participant count.    |      |
|countcompletion| n/a   | Sets where the participant count iterates. "beginning" increments the participant count when the condition is selected. "end" increments when the participant has finished all units in a root TDF. An integer unit number increments when the specified unit is started. Requires `setspec.loadbalancing` to be true. |      |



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
| countcompletion     | n/a | Sets where the participant count iterates at the unit level. Any unit with this tag will increment the participant count for the root TDF. Requires `setspec.loadbalancing` to be 'min' or 'max and `setspec.countcompletion` is not used.                           |  
   
## deliveryparams
"deliveryparams" is designated within each unit if it gives practices or quiz items of some type.
        
### Delivery Parameters Table

#### General and Display Settings
|Fields|Default|Explanation|
|---|---|---|
|showhistory|false|Enables scrolling history during practice|
|fontsize|3|CSS font size|
|initialview|0|Allows 2 stimuli parts for an item; the first of which is shown for initialview ms|
|readyPromptString||Display string between trials|
|readyPromptStringDisplayTime||Display time for the ready prompt string in ms|
|forceSpacing| True |Ensures a spacing of 2 in learningsessions, regardless of model, False: allows the unit to gracefully end when there are no available stimuli.|
|resetStudentPerformance | False | The user's displayed progress will be reset, historical data is preserved.|
#### Feedback, Timing, and Scoring
|Fields|Default|Explanation|
|---|---|---|
|forceCorrection|false|Forces the student to type the correct response after feedback|
|scoringEnabled|isLearningSession|Enables or disables scoring in learning session|
|correctprompt|0|Time in ms the system presents the "you got it right" message|
|feedbackType|default| defaults to unelaborated feedback, also refutational and dialog modes if setup with full MoFaCTS|
|purestudy|0|Time in ms the system presents the item when it is a study-only trial|
|drill|0|Time in ms the system waits before timeout, resets for each keypress|
|reviewstudy|0|Time in ms the system presents the item after failure in a drill|
|practiceseconds|0|The duration of practice for a learning session|
|correctscore|1|Amount score increases for correct response|
|incorrectscore|0|Amount score decreases for incorrect response|

#### User Control and Advanced Features
|Fields|Default|Explanation|
|---|---|---|
|skipstudy|false|If true, study trials can be skipped by pressing the spacebar|
|lockoutminutes|0|The number of minutes waited before the system allows the student to proceed|
|falseAnswerLimit|9999999|The number of incorrect responses provided for each button trial|
|useSpellingCorrection|false|Enables SymSpell spelling correction|
|allowPhoneticMatching|false|Enables Double Metaphone phonetic matching|
|autostopTimeoutThreshold|0|count the number of timeouts in a row. If we have seen that many (or more) timeouts in a row, then we leave the page.|
|optimalThreshold|none| Overrides any stimulus file optimum values (p.stimParameters[1]) with a probability to be used in learningsession selections|

## uiSettings
"uiSettings" is designated within each unit or setespec for giving practices or quiz items of some type.

uiSettings goes in setspec tutor.setspec.uiSettings or in the unit tutor.unit.uiSettigns

Here is a draft of the uiSettings documentation in a markdown table format. I've included descriptions based on the information provided in the code and issues. Please review and let me know if any changes or clarifications are needed.

| uiSetting Name | Options | Default | Description |
|----------------|---------|---------|-------------|
| displayReviewTimeoutAsBarOrText | "both" \| "bar" \| "text" \| "false" | "both" | Controls how the review timeout is displayed. "both" shows a progress bar and text countdown, "bar" shows only the progress bar, "text" shows only the text countdown, and "false" hides both. |
| displayReadyPromptTimeoutAsBarOrText | "both" \| "bar" \| "text" \| "false" | "both" | Controls how the ready prompt timeout is displayed. "both" shows a progress bar and text countdown, "bar" shows only the progress bar, "text" shows only the text countdown, and "false" hides both. |
| displayCardTimeoutAsBarOrText | "both" \| "bar" \| "text" \| "false" | "both" | Controls how the card timeout is displayed. "both" shows a progress bar and text countdown, "bar" shows only the progress bar, "text" shows only the text countdown, and "false" hides both. |
| displayTimeOutDuringStudy | true \| false | true | Determines whether timeouts are displayed during study trials. |
| displayUserAnswerInFeedback | "onCorrect" \| "onIncorrect" \| true \| false | "onIncorrect" | Controls when the user's answer is displayed in the feedback. "onCorrect" shows the answer only for correct responses, "onIncorrect" shows the answer only for incorrect responses, true shows the answer for both, and false never shows the answer. |
| displayPerformanceDuringStudy | true \| false | false | Determines whether performance information is displayed during study trials. |
| displayPerformanceDuringTrial | true \| false | true | Determines whether performance information is displayed during drill/test trials. |
| displayCorrectAnswerInCenter | true \| false | false | Controls whether the correct answer is displayed in the center of the screen during feedback. |
| singleLineFeedback | true \| false | false | Determines whether feedback is displayed on a single line or multiple lines. |
| feedbackDisplayPosition | "top" \| "middle" \| "bottom" | "middle" | Controls the position of the feedback display on the screen. |
| stimuliPosition | "top" \| "left" | "top" | Controls the position of the stimuli on the screen. |
| choiceButtonCols | number | 1 | Sets the number of columns for displaying multiple choice buttons. |
| onlyShowSimpleFeedback | "onCorrect" \| "onIncorrect" \| true \| false | "onCorrect" | Reduces feedback to just the word "Correct" or "Incorrect". "onCorrect" triggers this during correct responses, "onIncorrect" triggers this during incorrect responses, true enables both, and false disables this setting. |
| incorrectColor | HTML color | "darkorange" | Sets the color used for displaying incorrect feedback. |
| correctColor | HTML color | "green" | Sets the color used for displaying correct feedback. |
| instructionsTitleDisplay | "headerOnly" \| true \| false | "headerOnly" | Controls the display of the instructions page header. "headerOnly" shows only the word "Instructions", true shows the instructions header and lesson name, and false removes the header entirely. |
| experimentLoginText | string | "Amazon Turk ID" | Sets the placeholder text for the sign-in box where participants log in to experiments. |

Questions:
1. For `displayUserAnswerInFeedback`, the code suggests the default is "onIncorrect", but the issue description says the default is "onCorrect". Which is correct?
2. Are there any additional details or context needed for the `experimentLoginText` setting?
3. The issue mentions a `stackChoiceButtons` setting, but it's not present in the code. Should this be included in the documentation?