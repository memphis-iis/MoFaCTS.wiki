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

## learningsession

Some units are learning sessions and have practice described in the "learningsession" tag:

| Fields              | Default        | Explanation                                                                                                                                                                                                                                                                                                                             |
|---------------------|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| clusterlist         | not specified | This is a consecutive list of x-y pairs indicating the sequential chunks of clusters. All stimuli in each cluster are always used in learning sessions. For example, 0-6 12-17 would indicate the first 7 items, followed by items 13 to item 18. The example 12-17 0-6 is invalid, since it is nonsequential.                              |
| unitMode            | unspecified    | This is one of several possible stimulus selection algorithms that specifies a method to select the next item to display for the learning session. Threshold, ceiling, distance, highest, and unspecified (default) are current options.                                                                                                 |
| calculateProbability| not specified | This is a JavaScript code block that may define functions, but must ultimately return a value, typically a probability (p), that may be used in the selection algorithms. The code block will have access to a variety of state and history information for the user. The list of variables available is listed in the calculateSingleProb function in unitEngine.js file. |
|displayminseconds |0 (which implies no minimum)| This is the mininmum time the student may may use the learning session for before they may skip to the next unit by pressign continue (to ensure some practice)
|displaymaxseconds| 0 (which implies no maximuum)| This is the maximuum time the student may use the practice (to standardize practice amount for the unit)

- If a calculateProbability is used, you can rely on these values to compute the final probability used for selection.

| Description | Variable | Assignment | Explanation |
| --- | --- | --- | --- |
| Current Indices | p.clusterIndex | cardIndex | The current index of the cluster. |
| | p.stimIndex | stimIndex | The current index of the stimulus. |
| | p.hintLevel | hintLevel | The current hint level. |
| | p.pFunc | pFunc | The current probability function. |
| Top-level metrics | p.userTotalResponses | cardProbabilities. numQuestionsAnswered | The total number of questions answered by the user. |
| | p.userCorrectResponses | cardProbabilities.numCorrectAnswers | The total number of correct answers given by the user. |
| Instruction metrics | p.instructionQuestionResult | card.instructionQuestionResult | The result of the instruction question. |
| Card/cluster metrics | p.questionSuccessCount | card.priorCorrect | The count of successful questions. |
| | p.questionFailureCount | card.priorIncorrect | The count of failed questions. |
| | p.questionTotalTests | p.questionSuccessCount + p.questionFailureCount | The total number of question tests. |
| | p.questionStudyTrialCount | card.priorStudy | The count of study trials for the question. |
| | p.questionSecsSinceLastShown | elapsed (card.lastSeen) | Seconds since the question was last shown. |
| | p.questionSecsSinceFirstShown | elapsed (card.firstSeen) | Seconds since the question was first shown. |
| | p.questionSecsPracticingOthers | secs (card.otherPracticeTime) | Seconds spent practicing other questions. |
| Stimulus/cluster-version metrics | p.stimSecsSinceLastShown | elapsed (stim.lastSeen) | Seconds since the stimulus was last shown. |
| | p.stimSecsSinceFirstShown | elapsed (stim.firstSeen) | Seconds since the stimulus was first shown. |
| | p.stimSecsPracticingOthers | secs (stim.otherPracticeTime) | Seconds spent practicing other stimuli. |
| | p.stim | stimCluster.stims[stimIndex] | The current stimulus. |
| | p.stimSuccessCount | stim.priorCorrect | The count of successful stimuli. |
| | p.stimFailureCount | stim.priorIncorrect | The count of failed stimuli. |
| | p.stimStudyTrialCount | stim.priorStudy | The count of study trials for the stimulus. |
| | p.stimResponseText | stripSpacesAndLowerCase (answerText) | The response text for the stimulus, with spaces removed and converted to lowercase. |
| | p.answerText | answerText.replace (/./g, '_') | The answer text with all characters replaced by underscores. |
| Response metrics | p.resp | cardProbabilities.responses [p.stimResponseText] | The response object for the current stimulus response text. |
| | p.responseSuccessCount | p.resp.priorCorrect | The count of successful responses. |
| | p.responseFailureCount | p.resp.priorIncorrect | The count of failed responses. |
| | p.responseOutcomeHistory | JSON.parse(JSON.stringify (p.resp.outcomeStack)) | The outcome history of the response, deep-copied. |
| | p.responseSecsSinceLastShown | elapsed (p.resp.lastSeen) | Seconds since the response was last shown. |
| | p.responseStudyTrialCount | p.resp.priorStudy | The count of study trials for the response. |
| Cluster metrics | p.clusterPrevious CalculatedProbabilities | JSON.parse(JSON.stringify (card.previousCalculatedProbabilities))||
||p.clusterOutcomeHistory|JSON.parse (JSON.stringify(card.outcomeStack));||
||p.syllables|stimSyllableData.length||
||p.syllablesArray|stimSyllableData.syllables||
||p.stimParameters|stimCluster.stims[stimIndex].params. split(',').map((x) => _.floatval(x))||
||p.stimOutcomeHistory|JSON.parse (JSON.stringify(stim.outcomeStack))||
||p.overallOutcomeHistory|Session.get('overallOutcomeHistory')||

Also: allow prob function to disable stim item in the probability function set p.available to false to disable it.


And these functions:
pFunc.testFunction: A function that logs a test message to a client console.
pFunc.mul(m1, m2): Calculates the dot product of two arrays m1 and m2.
pFunc.logitdec(outcomes, decay): Computes the log-odds of success given outcomes and a decay factor, useful in probability calculations.
pFunc.recency(age, d): Computes a recency value based on age and a decay parameter d.
pFunc.quaddiffcor(seq, probs): Calculates the quadratic difference correlation between two arrays seq and probs.
pFunc.quaddiffincor(seq, probs): Calculates the quadratic difference inverse correlation between two arrays seq and probs.
pFunc.linediffcor(seq, probs): Calculates the linear difference correlation between two arrays seq and probs.
pFunc.linediffincor(seq, probs): Calculates the linear difference inverse correlation between two arrays seq and probs.
pFunc.arrSum(arr): Computes the sum of all elements in an array arr.
pFunc.errlist(seq): Generates a list of absolute errors for each element in an array seq.

Example of Learning session unit:
```json
{{
				"unitinstructions": "<p>Welcome to MoFaCTS! </p>\n <p>How it Works: fill-in-the-blank to complete each sentence from your textbook. MoFaCTS helps you practice - you are not graded on your performance, and it expects you to get answers wrong. MoFaCTS automatically moves on to the next flashcard so you can keep practicing at a good pace, and come back to difficult ones later.</p>\n <p>Progress: The Progress page shows how much practice you have done and how well you have learned the material to help you decide if you should keep practicing.</p>\n <p>Audio Settings: You can silently read and type your answers, or the system can read the questions out loud and detect your spoken answers.</p>\n <p>Practice Tips</p>\n <ul>\n <li>Read your textbook before using MoFaCTS</li>\n </ul>\n <ul>\n <li>Use the Refutation and Dialogue Feedback if you need help learning why you got an answer wrong</li>\n <li>This is not a test! It&rsquo;s ok to get answers wrong. The system will help you practice those items.</li>\n <li>If you have any technical problems, use the &ldquo;Report Error&rdquo; button to automatically alert the programmers about your issue.</li>\n </ul>",
				"unitname": "Learning unit",
				"learningsession": {
					"clusterlist": "0-77",
					"unitMode": "distance",
					"calculateProbability": "function arrSum(arr){return arr.reduce(function(a,b){return a + b}, 0)}  \n      function errlist(seq) {  return seq.map(function(value) {return Math.abs(value - 1)})}\n var intercept;\n if (p.hintLevel==0) {intercept=.65} else if (p.hintLevel==1) {intercept=1.27} else {intercept=1.81}\n var clozeProbability =p.stim.tags ? (p.stim.tags.clozeProbability || 0) : 0;\n var sentenceWeight =p.stim.tags ? (p.stim.tags.sentenceWeight || 0) : 0;\n p.y = intercept +\n .867 * pFunc.logitdec(\n p.overallOutcomeHistory.slice(Math.max(p.overallOutcomeHistory.length-60,1),\n p.overallOutcomeHistory.length), .9476214) +\n 3.1 * pFunc.recency(p.stimSecsSinceLastShown, .2397691) +\n 1.64 * pFunc.recency(p.responseSecsSinceLastShown, .01779432) +\n .0823*Math.log(parseFloat(clozeProbability))+\n -.0722*Math.log(parseFloat(sentenceWeight))+\n -.50* Math.log(p.answerText.length)+.14 * arrSum(p.stimOutcomeHistory) -.19 * arrSum(errlist(p.stimOutcomeHistory));\n p.probability = 1.0 / (1.0 + Math.exp(-p.y)); \n return p\n"
				},
				"deliveryparams": {
					"useSpellingCorrection": "false",
					"allowPhoneticMatching": "true",
					"autostopTimeoutThreshold": "2",
					"allowFeedbackTypeSelect": "true",
					"feedbackType": "refutational",
					"refutationstudy": "25000",
					"drill": "30000",
					"purestudy": "16000",
					"skipstudy": "false",
					"reviewstudy": "6000",
					"correctprompt": "750",
					"fontsize": "3",
					"correctscore": "1",
					"incorrectscore": "0",
					"allowstimulusdropping": "true"
				}
			}}
```

### unitMode Functions and Corresponding Keys

| Old Name                                  | New Name                                       | Keyword          |
| ----------------------------------------- | ---------------------------------------------- | ---------------- |
| `findMinProbCardAndHintLevel`              | `selectCardAndHintWithLowestProbability`       | Fallback Mechanism|
| `findMaxProbCardAndHintLevel`              | `selectCardAndHintWithHighestProbability`      | Highest          |
| `findMinProbDistCard`                      | `selectCardAndHintClosestToOptimalProbability` | Distance         |
| `findMaxProbCardThresholdCeilingPerCard`   | `selectCardAndHintBelowOptimalProbability`     | ThresholdCeiling |


### unitModes 

### 1. `selectCardAndHintWithLowestProbability` (Old: `findMinProbCardAndHintLevel`)

#### Logic:
1. **Initialization**: Initializes `currentMin` to 1.00001 and indices for cluster, stimulus, and hint level to -1.
2. **Card Filtering**: Iterates through an array of cards, filtering out those that cannot be used or have been recently seen.
3. **Probability Comparison**: Compares `probabilityEstimate` of each filtered stimulus and its associated hint levels to `currentMin`. Updates `currentMin` and indices if a lower probability is found.

### 2. `selectCardAndHintWithHighestProbability` (Old: `findMaxProbCardAndHintLevel`)

#### Logic:
1. **Initialization**: Similar to `selectCardAndHintWithLowestProbability`, initializes `currentMax` but sets it to a low value (e.g., -1) and sets indices to -1.
2. **Card Filtering**: Uses the same filtering criteria as `selectCardAndHintWithLowestProbability`.
3. **Probability Comparison**: Searches for the highest `probabilityEstimate` among the filtered stimuli and their hint levels, updating `currentMax` and the indices accordingly.

### 3. `selectCardAndHintClosestToOptimalProbability` (Old: `findMinProbDistCard`)

#### Logic:
1. **Initialization**: Initializes a variable `currentMin` to 50.0 and indices for the cluster, stimulus, and hint level to -1. An additional variable `optimalProb` is also initialized but not assigned a value at this point.
2. **Card Filtering**: Iterates through an array of cards (`cards`), skipping those that are not usable (`!card.canUse`) or have been recently seen (`card.trialsSinceLastSeen <= 1`).
3. **Stimulus and Optimal Probability**: For each valid card, it iterates through its associated stimuli (`card.stims`). For each stimulus, an `optimalProb` is calculated based on certain yet-to-be-determined parameters.
4. **Distance Calculation**: It then computes the distance (`dist`) as the absolute difference between the logarithm of the stimulus's `probabilityEstimate` and `optimalProb`.
5. **Minimum Distance and Probability**: Updates `currentMin` and the respective indices if the calculated distance (`dist`) is less than `currentMin`.### 4. `selectCardAndHintBelowOptimalProbability` (Old: `findMaxProbCardThresholdCeilingPerCard`)

#### Logic:
1. **Initialization**: Initializes `currentMax` to 0 and sets indices for the cluster, stimulus, and hint level to -1.
2. **Card Filtering**: Similar to the other functions, it filters out cards that are either not usable or have been recently seen.
3. **Stimulus and Threshold/Ceiling**: For each valid card, the function iterates through its stimuli (`card.stims`). For each stimulus, it checks whether its `probabilityEstimate` falls between a lower threshold and an upper ceiling, the values of which could be dynamically determined or statically set.
4. **Maximum Probability within Bounds**: If the `probabilityEstimate` for a stimulus is higher than `currentMax` but within the defined bounds (threshold and ceiling), `currentMax` and the respective indices are updated.Also, initializes a `threshold` and `ceiling`.
2. **Card Filtering**: Filters cards based on usability and recent exposure.
3. **Probability, Threshold, and Ceiling Comparison**: Compares `probabilityEstimate` of each filtered stimulus to `currentMax`, but also checks against a predefined `threshold` and `ceiling`. Updates `currentMax` and indices if conditions are met.


## assessmentsession
An Assessment Session portion of a TDF is a uniquely tailored set of unit “rules” that defines the schedule creation process. Assessment, factorial designs, and survey unit creation is done with the "assessmentsession" field which is the alternative to the "learningsession" field. 
      
The following required fields are specified for assessmentsession:

- conditiontemplatesbygroup This is where the sequence is setup. It has several necessary components to lay out a schedule. this layout is rather trivial for simple randomized or unrandomized blocks of items, but becomes more complex as spacing and repetition of items are interleaved together. The system this allows randomized assignment of items to complex fixed schedules that may also include further sequence randomization.
  - groupnames letters to indicate the names of conditions of practice applying to sequences of item or cluster practices. 
Contains single-character group names for each set of templates A to K (e.g. A, B, C, … K).
  - clustersrepeated this is how many time each cluster is repeated, it is the template length for each of the groupnames. Contained integers determine the number of times a cluster will repeat in a template. ex. <clustersrepeated>1 3 3</clustersrepeated> Clusters will be displayed once in group A, repeated three times in both groups B and C
  - templatesrepeated this is how many templates there are for each groupname. Contained integers determine the number of times a template will repeat. ex. <templatesrepeated>2 2 2</templatesrepeated> *Previously <grouptemplatenum> Groups A, B, and C will all be presented twice.
  - group this is a list for each group of a,b,c,d (4 csv values) for each trial within each repetition of each groupname. The first value, a, is the stimulus item within the cluster (0 indexed) with r indicating a random index (see randomchoices below). The second value, b, is the dispay mode, e.g. f is standard text responses, b is a button trial. The third value, c,  is the type a test without feedback (t), test with feedback (d), or feedback only (s). The 4th value is the 0 index location of this trial within the "template" for example 2,f,d,0 2,f,d,18 2,f,d,36 indicates 3 fill-in trials for the 3rd stimulus in the cluster with the second trial 18 trials after the first and the third 18 trials after the second. This would require 3 positions in the initialpositions list, X_1 X_2 X_3

Once the base units of the schedule are laid out as above, the subsequent components interleave these patterns and allow various types of additional randomization. Keep in mind (and it can be important in multiunit designs) the setspec has shuffles and swapclusters tags which do randomization that applies the same to all units, while these tags below only randomize within the the unit. Thus they (e.g. assignrandomclusters) will not produce the same assignments across units. In some complex cases this is needed.

- initialpositions a list of the positions of the stimuli repetitions for the groups.  The key information here is the start location of each of the template repetitions. the template itself allow inference of the other positions, but the software requires them (it also serves as a logic checksum for the schedule). It is best to inspect examples to see how this works. In the example below, there are 3 groups, with 39 items per group, but since each is only given once, it appears only once in this list that places the 117 repetitions for the items assigned to each group. Group A (39 entries) is completed first, then group B, then group C.
- randomizegroups not used in recent memory (could be removed)
Boolean value that determines randomization within a group name.
ex. <randomizegroups>true</randomizegroups> *Previously <randomizeconditionsbygroup>
- clusterlist this is a consecutive list of x-y pairs indicating the sequential chunks of clusters, e.g. 0-6 12-17 would indicate the first 7 items, followed by items 13 to item 18. The example 12-17 0-6 is invalid, since it is inconsequential. ex. <clusterlist>0-7</clusterlist> If there are 10 clusters, only 0-7 will be used
- permutefinalresult is the last step in creating the sequence (which is saved to the unitstate ? for that tdf for that user) each of these regions o the schedule is randomly ordered individually, then the regions (chunks) are pasted back in the same order. ex. <permutefinalresult>0-10</permutefinalresult> or <permutefinalresult>0-3 4-7 8-10</permutefinalresult> Both of the above are acceptable forms, the latter being the format for partitioned permutations.
- assignrandomclusters this causes the assessment session, as a first step in making the schedule, to rerandomize the clusters (typically they are first randomized globally in the setspec which makes them random during the initial unit). To do random assignment for subsequent units this is needed because often subsequent units need to be randomized relative to initial units. for example in a pretest,learning, posttest design, you might need 3 randomization of the order
Boolean value that determines if clusters are to be randomly assigned to groups.
ex. <assignrandomclusters>false</assignrandomclusters>
- randomchoices is the number of choice if the stimuli is selected randomly








Example of assessment session unit:
```json
{{
				"unitname": "Posttest",
				"unitinstructions": "<p>Thank you for continuing with the experiment. You have now reached the posttest.<br><br> In the posttest, you will be presented with the 117 Chinese character components. Some of these you may not have seen in session 1 since not all items are introduced for all participants. Your task is to type the corresponding English meaning for each component. The timing and feedback will follow the same format as Part 1.</p>",
				"deliveryparams": {
					"drill": "10000",
					"purestudy": "16000",
					"skipstudy": "false",
					"reviewstudy": "6000",
					"correctprompt": "1000",
					"fontsize": "3",
					"correctscore": "1",
					"incorrectscore": "0"
				},
				"assessmentsession": {
					"conditiontemplatesbygroup": {
						"groupnames": "A B C",
						"clustersrepeated": "1 1 1",
						"templatesrepeated": "39 39 39",
						"group": [
						"0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0","0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0","0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0 0,f,d,0"
						]
						},
					"initialpositions": "A_1 A_2 A_3 A_4 A_5 A_6 A_7 A_8 A_9 A_10 A_11 A_12 A_13 A_14 A_15 A_16 A_17 A_18 A_19 A_20 A_21 A_22 A_23 A_24 A_25 A_26 A_27 A_28 A_29 A_30 A_31 A_32 A_33 A_34 A_35 A_36 A_37 A_38 A_39 B_1 B_2 B_3 B_4 B_5 B_6 B_7 B_8 B_9 B_10 B_11 B_12 B_13 B_14 B_15 B_16 B_17 B_18 B_19 B_20 B_21 B_22 B_23 B_24 B_25 B_26 B_27 B_28 B_29 B_30 B_31 B_32 B_33 B_34 B_35 B_36 B_37 B_38 B_39 C_1 C_2 C_3 C_4 C_5 C_6 C_7 C_8 C_9 C_10 C_11 C_12 C_13 C_14 C_15 C_16 C_17 C_18 C_19 C_20 C_21 C_22 C_23 C_24 C_25 C_26 C_27 C_28 C_29 C_30 C_31 C_32 C_33 C_34 C_35 C_36 C_37 C_38 C_39",
					"randomizegroups": "false",
					"clusterlist": "0-116",
					"permutefinalresult": "0-116",
					"assignrandomclusters": "false"
				}
			}}
```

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