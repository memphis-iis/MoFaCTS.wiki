# Content Creation and Posting

**Last Updated:** 2025-01-12 | **For:** Teachers & Content Creators | **Level:** Intermediate to Advanced

> 💡 **New to content creation?** Start with the [Quick Start Guide](Quick-Start-Content-Creation) for a beginner-friendly introduction!

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [TDF File Structure](#training-tutor-definition-file-tdf)
   - [Setspec (Lesson Settings)](#setspec)
   - [Units](#unit)
   - [Delivery Parameters](#deliveryparams)
   - [UI Settings](#mofacts-ui-settings)
3. [Related Guides](#see-also)

---

## Overview

To setup content for students, yourself, or someone else, you must create **2 files**:

1. **TDF (Training/Tutor Definition File)** - Controls lesson behavior and structure
2. **Stimulus File** - Contains the actual questions and answers

> 💡 **Best Practice:** Download an example from your server (all demo files are free to download) and build from there.

---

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
| speechAPIKey | n/a | Google SR API key (see [Audio & Speech Settings](Audio-and-Speech-Settings) for full details)
| audioInputEnabled | False | Whether SR is available (see [Audio & Speech Settings](Audio-and-Speech-Settings)) |no
| audioInputSensitivity | 20 | Microphone gain (0-60) (see [Audio & Speech Settings](Audio-and-Speech-Settings)) | no
| speechIgnoreOutOf GrammarResponses | True | Whether to ignore out-of-grammar responses (see [Audio & Speech Settings](Audio-and-Speech-Settings))
| speechOutOf GrammarFeedback | "Not a possible response." | Message for out-of-grammar responses (see [Audio & Speech Settings](Audio-and-Speech-Settings))
| enableAudio PromptAndFeedback |False| Enable text-to-speech (see [Audio & Speech Settings](Audio-and-Speech-Settings)) | no
| audioPrompt SpeakingRate | 1 | TTS speed 0.25-4.0 (see [Audio & Speech Settings](Audio-and-Speech-Settings))
| textToSpeechAPIKey |n/a  | Google TTS API key (see [Audio & Speech Settings](Audio-and-Speech-Settings))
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

# MoFaCTS UI Settings

MoFaCTS reads `uiSettings` from the tutor definition file. Most options can be supplied globally in `setspec.uiSettings` and overridden per unit; the login prompt text is lesson-only and comes strictly from `setspec`.

## Lesson-Level Only (setspec.uiSettings)
| uiSetting Name | Options | Default | Description |
|----------------|---------|---------|-------------|
| `experimentLoginText` | string | "Amazon Turk ID" | Supplies the prompt text shown on the experiment login screen before any units run. Retrieved exclusively from `setspec.uiSettings`. |

## Shared Lesson/Unit Settings
The following settings can be defined in `setspec.uiSettings` for a lesson-wide default or overridden within individual units via `unit.uiSettings`.

### Main Trial Interface (question on screen)
| uiSetting Name | Options | Default | Description |
|----------------|---------|---------|-------------|
| `displayCardTimeoutAsBarOrText` | "both" \| "bar" \| "text" \| "false" | "both" | Controls the countdown shown while the main prompt is visible. |
| `displayTimeOutDuringStudy` | true \| false | true | Shows or hides the main-prompt timer during study trials. |
| `displayPerformanceDuringStudy` | true \| false | false | Toggles live performance indicators during study trials. |
| `displayPerformanceDuringTrial` | true \| false | true | Toggles live performance indicators during drill/test trials. |
| `stimuliPosition` | "top" \| "left" | "top" | Sets the placement of the prompt relative to the response area. |
| `choiceButtonCols` | number | 1 | Sets the number of columns used for multiple-choice options. |
| `showStimuliBox` | true \| false | true | Adds or removes the background frame around the prompt. |
| `stimuliBoxColor` | CSS color \| Bootstrap class | "alert-bg" | Defines the color/class applied to the prompt frame. |
| `inputPlaceholderText` | string | "Type your answer here..." | Sets placeholder text inside open-response inputs. |

### Pre-Trial & Navigation Controls (before advancing)
| uiSetting Name | Options | Default | Description |
|----------------|---------|---------|-------------|
| `displayReadyPromptTimeoutAsBarOrText` | "text" \| "false" | "false" | Shows or hides the ready-prompt countdown text. (Progress bar support removed.) |
| `displayConfirmButton` | true \| false | false | Adds a confirm button that must be enabled before moving past the current prompt. |
| `continueButtonText` | string | "Continue" | Provides the label used on Continue/Confirm buttons. |
| `skipStudyButtonText` | string | "Skip" | Labels the optional Skip Study button when present. |
| `instructionsTitleDisplay` | "headerOnly" \| true \| false | "headerOnly" | Controls the header shown on instruction screens preceding units. |
| `lastVideoModalText` | string | "This is the last video, do not progress unless finished with this lesson." | Overrides the message that appears in the final video modal before returning to prompts. |

### Feedback & Review Interface (after answering)
| uiSetting Name | Options | Default | Description |
|----------------|---------|---------|-------------|
| `displayReviewTimeoutAsBarOrText` | "both" \| "bar" \| "text" \| "false" | "both" | Chooses how the review countdown is shown after incorrect answers. |
| `displayUserAnswerInFeedback` | "onCorrect" \| "onIncorrect" \| true \| false | "onIncorrect" | Appends the learner's submitted response to the feedback label for the specified outcomes. When combined with simple feedback, the learner answer only shows if another element (such as the centered answer panel) is visible. |
| `displayCorrectAnswerInCenter` | true \| false | false | Moves the correct answer into the dedicated panel between the prompt and response area; helpful when the feedback label itself is kept short. |
| `singleLineFeedback` | true \| false | false | Keeps the feedback label on one line by stripping extra line breaks; set to false when the answer should drop beneath the Correct/Incorrect text. |
| `feedbackDisplayPosition` | "top" \| "middle" \| "bottom" | "middle" | Chooses whether the feedback label renders in the top prompt area, the center overlay, or the lower panel, changing where the Correct/Incorrect text (and any appended answer) appears. |
| `onlyShowSimpleFeedback` | "onCorrect" \| "onIncorrect" \| true \| false | "onCorrect" | Replaces the full feedback sentence with a colorized 'Correct.'/'Incorrect.' label for the selected outcomes; combine with the centered answer panel if you still need the answer visible. |
| `suppressFeedbackDisplay` | true \| false | false | Hides the feedback interface entirely, immediately advancing after an answer. |
| `incorrectColor` | HTML color | "darkorange" | Color used for "Incorrect" labels in feedback. |
| `correctColor` | HTML color | "green" | Color used for "Correct" labels in feedback. |

#### Feedback Interactions
- Turning on `onlyShowSimpleFeedback` keeps the top/bottom label concise; enable `displayCorrectAnswerInCenter` if you still want the full answer visible beneath the prompt.
- `singleLineFeedback` = true keeps the label inline, while false adds a break so the answer text can appear on the next line inside the same container.
- `feedbackDisplayPosition` swaps which DOM container receives the label: top (`UserInteraction`), middle (`feedbackOverride` overlay), or bottom (`userLowerInteraction`).
- `displayUserAnswerInFeedback` appends the learner response unless simple feedback replaces the message; pair it with the centered answer panel when you want both.

---

## 📚 See Also

- **[Quick Start: Content Creation](Quick-Start-Content-Creation)** - Beginner-friendly guide
- **[Learning Sessions](learningsession-(learning-units))** - Create adaptive learning units
- **[Assessment Sessions](assessmentsession-(assessment-units))** - Create tests and quizzes
- **[Video Sessions](videosession-(video-units-and-adaptive-logic))** - Create video units with adaptive questions
- **[Stimulus Files](Stimulus-files-(content))** - Question content and media
- **[Trial Types Reference](Trial-Types-Reference)** - Understanding d, t, s, m, n, i, f trial types
- **[Audio & Speech Settings](Audio-and-Speech-Settings)** - Configure speech recognition and text-to-speech
- **[Data Output](Data-Output)** - Analyze student performance
- **[FAQ](FAQ)** - Common questions and troubleshooting

---

**Questions?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).
