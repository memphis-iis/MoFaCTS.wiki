# Learning Sessions (Learning Units)

**Last Updated:** 2026-05-07 | **For:** Teachers & Content Creators | **Level:** Advanced

---

##  What is a Learning Session?

A **learning session** is a unit where MoFaCTS uses AI-style adaptive scheduling, implemented through configurable cognitive memory models and probability calculations, to select which question to show the student next. Unlike assessment sessions (which have a fixed sequence), learning sessions continuously adapt based on:

- Student's correct and incorrect answers
- Time since last seeing each question
- Overall performance trends
- Spacing and retention intervals

This supports the testing effect by giving learners repeated retrieval practice and concentrating practice on items that the model predicts need more work.

A learning unit may also include `unitinstructions`; these display before adaptive practice. For a screen with only instructions and no practice items, omit `learningsession` and use an instruction-only unit instead.

---

##  When to Use Learning Sessions

 **Use learning sessions for:**
- Practice and review activities
- Long-term retention training
- Adaptive flashcard-style learning
- Mastery-based learning

 **Don't use learning sessions for:**
- Standardized tests (use [assessment sessions](assessmentsession-(assessment-units)) instead)
- Fixed-order tutorials
- Pre/post tests requiring consistent ordering

---

##  Learning Session Configuration

> Prerequisites: understand [Stimulus Files](Stimulus-files-(content)), [Trial Types Reference](Trial-Types-Reference), and [Learning Algorithms Reference](Learning-Algorithms-Reference) before customizing adaptive behavior.

## Resume and Persistence Behavior

Learning sessions now resume from committed history rather than a persisted per-card cache.

- After each completed trial, the canonical saved record is the history row for that trial.
- On resume, MoFaCTS reconstructs learning state from history and recomputes probabilities fresh.
- The next card shown after resume may differ from the card that was on screen before reload if forgetting or other time-sensitive model inputs have changed.
- If a card was displayed but not answered before reload, there is no new committed history for that card, so the unit restarts from its deterministic unit-start state and current history.

Learning sessions are configured in a unit using the `learningsession` tag:

| Fields              | Default        | Explanation                                                                                                                                                                                                                                                                                                                             |
|---------------------|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| clusterlist         | not specified | This is a consecutive list of x-y pairs indicating the sequential chunks of clusters. All stimuli in each cluster are always used in learning sessions. For example, 0-6 12-17 would indicate the first 7 items, followed by items 13 to item 18. The example 12-17 0-6 is invalid, since it is nonsequential.                              |
| unitMode            | unspecified    | This is the selection algorithm that specifies a method to select the next item to display for the learning session. Thresholdceiling and distance are current options described below.                                                                                                 |
| calculateProbability| not specified | This is a JavaScript code block that may define functions, but must ultimately return a value, typically a probability (p), that may be used in the selection algorithms. The code block will have access to a variety of state and history information for the user. The list of variables available is listed in the `calculateSingleProb` function in `mofacts/client/views/experiment/unitEngine.ts`. |
|displayminseconds |0 (which implies no minimum)| This is the minimum time the student may use the learning session before they may skip to the next unit by pressing continue (to ensure some practice)
|displaymaxseconds| 0 (which implies no maximum)| This is the maximum time the student may use the practice (to standardize practice amount for the unit)

Learning-session `deliveryparams` are documented in [Content Creation Reference Tables](Content-Creation-Reference-Tables#deliveryparams).

`learningsession` is for units that should generate adaptive practice trials. If the intended unit is only a transition, explanation, consent, or completion screen, use an instruction-only unit with instruction fields and no `learningsession` object.

For first-introduction behavior, `deliveryparams.studyFirst` can be set to a probability from `0` to `1` to control how often newly introduced items begin with a study trial instead of a normal drill trial. `0` means never, `1` means always, and values such as `0.1`, `0.5`, or `0.9` give that proportion of first introductions a study trial.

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
| Cluster metrics | p.clusterPreviousCalculatedProbabilities | JSON.parse(JSON.stringify(card.previousCalculatedProbabilities)) | Previously calculated probabilities for this cluster. |
| Cluster metrics | p.clusterOutcomeHistory | JSON.parse(JSON.stringify(card.outcomeStack)) | Outcome history for this cluster. |
| Cluster metrics | p.syllables | stimSyllableData.length | Number of syllables in the current answer. |
| Cluster metrics | p.syllablesArray | stimSyllableData.syllables | Syllable tokens for the current answer. |
| Cluster metrics | p.stimParameters | stimCluster.stims[stimIndex].params.split(',').map((x) => _.floatval(x)) | Parsed numeric params for the current stim. |
| Cluster metrics | p.stimOutcomeHistory | JSON.parse(JSON.stringify(stim.outcomeStack)) | Outcome history for the current stim version. |
| Cluster metrics | p.overallOutcomeHistory | Session-derived from committed history | Outcome history available to the probability model at runtime. |
| Cluster metrics | p.overallStudyHistory | Session-derived from committed history | Practice order array with 1 for studies and 0 for drills. |

Also: allow prob function to disable stim item in the probability function set p.available to false to disable it.

### Starter `calculateProbability` model

For authors who want a practical starting point, this model is a reasonable default for many standard practice lessons:

```javascript
p.y = -0.77 + .665 * pFunc.logitdec( p.overallOutcomeHistory.slice( Math.max(p.overallOutcomeHistory.length-60,  0),   p.overallOutcomeHistory.length),  .966)+ .51* (p.stimSuccessCount) + 11.1 * pFunc.recency(p.stimSecsSinceLastShown,  .443) ; p.probability = 1.0 / (1.0 + Math.exp(-p.y));  return p
```

This form was adapted from a multiday high school practice experiment supported by NSF and is included here as a useful authoring baseline rather than a universal best model.



Example of Learning session unit:
```json
{
				"unitinstructions": "<p>Welcome to MoFaCTS! </p>\n <p>How it Works: fill-in-the-blank to complete each sentence from your textbook. MoFaCTS helps you practice - you are not graded on your performance, and it expects you to get answers wrong. MoFaCTS automatically moves on to the next flashcard so you can keep practicing at a good pace, and come back to difficult ones later.</p>\n <p>Progress: The Progress page shows how much practice you have done and how well you have learned the material to help you decide if you should keep practicing.</p>\n <p>Audio Settings: You can silently read and type your answers, or the system can read the questions out loud and detect your spoken answers.</p>\n <p>Practice Tips</p>\n <ul>\n <li>Read your textbook before using MoFaCTS</li>\n </ul>\n <ul>\n <li>Use the Refutation and Dialogue Feedback if you need help learning why you got an answer wrong</li>\n <li>This is not a test! It&rsquo;s ok to get answers wrong. The system will help you practice those items.</li>\n <li>If you have any technical problems, use the &ldquo;Report Error&rdquo; button to automatically alert the programmers about your issue.</li>\n </ul>",
				"unitname": "Learning unit",
				"learningsession": {
					"clusterlist": "0-77",
					"unitMode": "distance",
					"calculateProbability": "var intercept;\n if (p.hintLevel==0) {intercept=.65} else if (p.hintLevel==1) {intercept=1.27} else {intercept=1.81}\n var clozeProbability =p.stim.tags ? (p.stim.tags.clozeProbability || 0) : 0;\n var sentenceWeight =p.stim.tags ? (p.stim.tags.sentenceWeight || 0) : 0;\n p.y = intercept +\n .867 * pFunc.logitdec(\n p.overallOutcomeHistory.slice(Math.max(p.overallOutcomeHistory.length-60,1),\n p.overallOutcomeHistory.length), .9476214) +\n 3.1 * pFunc.recency(p.stimSecsSinceLastShown, .2397691) +\n 1.64 * pFunc.recency(p.responseSecsSinceLastShown, .01779432) +\n .0823*Math.log(parseFloat(clozeProbability))+\n -.0722*Math.log(parseFloat(sentenceWeight))+\n -.50* Math.log(p.answerText.length)+.14 * arrSum(p.stimOutcomeHistory) -.19 * arrSum(errlist(p.stimOutcomeHistory));\n p.probability = 1.0 / (1.0 + Math.exp(-p.y)); \n return p\n"
				},
				"deliveryparams": {
					"allowPhoneticMatching": "true",
					"autostopTimeoutThreshold": "2",
					"allowFeedbackTypeSelect": "true",
					"feedbackType": "refutational",
					"studyFirst": "0.5",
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
			}
```


## unitModes 

### 'distance' using function `selectCardAndHintClosestToOptimalProbability`
Pick the item closest to optimal probability, where distance is measured in logit units (which solves problems with probability having a cieling).

### 'thresholdcieling' using function `selectCardAndHintBelowOptimalProbability` 
Pick the item closest to the optimal probability, but below

## See Also

- [Learning Algorithms Reference](Learning-Algorithms-Reference) - Probability model and unitMode details
- [Content Creation Reference Tables](Content-Creation-Reference-Tables) - Delivery parameters
- [Assessment Sessions](assessmentsession-(assessment-units)) - Fixed-order tests and quizzes
- [Trial Types Reference](Trial-Types-Reference) - Understanding d, t, s, m, n, i, f trial types
- [Troubleshooting](Troubleshooting) - Canonical issue triage

## Operational Validation

1. Validate at least one real student launch for this unit.
2. Verify intended response/timing behavior in Data Output rows.
3. If media is used, verify canonical media references resolve during runtime.





