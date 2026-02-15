# Learning Sessions (Learning Units)

**Last Updated:** 2025-01-12 | **For:** Teachers & Content Creators | **Level:** Advanced

---

## 📖 What is a Learning Session?

A **learning session** is a unit where MoFaCTS uses artificial intelligence to adaptively select which question to show the student next. Unlike assessment sessions (which have a fixed sequence), learning sessions continuously adapt based on:

- Student's correct and incorrect answers
- Time since last seeing each question
- Overall performance trends
- Spacing and retention intervals

This creates an optimized learning experience where students practice what they need most, when they need it most.

---

## 🎯 When to Use Learning Sessions

✅ **Use learning sessions for:**
- Practice and review activities
- Long-term retention training
- Adaptive flashcard-style learning
- Mastery-based learning

❌ **Don't use learning sessions for:**
- Standardized tests (use [assessment sessions](assessmentsession-(assessment-units)) instead)
- Fixed-order tutorials
- Pre/post tests requiring consistent ordering

---

## 📋 Learning Session Configuration

Learning sessions are configured in a unit using the `learningsession` tag:

| Fields              | Default        | Explanation                                                                                                                                                                                                                                                                                                                             |
|---------------------|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| clusterlist         | not specified | This is a consecutive list of x-y pairs indicating the sequential chunks of clusters. All stimuli in each cluster are always used in learning sessions. For example, 0-6 12-17 would indicate the first 7 items, followed by items 13 to item 18. The example 12-17 0-6 is invalid, since it is nonsequential.                              |
| unitMode            | unspecified    | This is the selection algorithm that specifies a method to select the next item to display for the learning session. Thresholdceiling and distance are current options described below.                                                                                                 |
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
||p.overallStudyHistory|Session.get('overallStudyHistory')| practice order array with 1 for studies and 0 for drills |

Also: allow prob function to disable stim item in the probability function set p.available to false to disable it.



Example of Learning session unit:
```json
{{
				"unitinstructions": "<p>Welcome to MoFaCTS! </p>\n <p>How it Works: fill-in-the-blank to complete each sentence from your textbook. MoFaCTS helps you practice - you are not graded on your performance, and it expects you to get answers wrong. MoFaCTS automatically moves on to the next flashcard so you can keep practicing at a good pace, and come back to difficult ones later.</p>\n <p>Progress: The Progress page shows how much practice you have done and how well you have learned the material to help you decide if you should keep practicing.</p>\n <p>Audio Settings: You can silently read and type your answers, or the system can read the questions out loud and detect your spoken answers.</p>\n <p>Practice Tips</p>\n <ul>\n <li>Read your textbook before using MoFaCTS</li>\n </ul>\n <ul>\n <li>Use the Refutation and Dialogue Feedback if you need help learning why you got an answer wrong</li>\n <li>This is not a test! It&rsquo;s ok to get answers wrong. The system will help you practice those items.</li>\n <li>If you have any technical problems, use the &ldquo;Report Error&rdquo; button to automatically alert the programmers about your issue.</li>\n </ul>",
				"unitname": "Learning unit",
				"learningsession": {
					"clusterlist": "0-77",
					"unitMode": "distance",
					"calculateProbability": "var intercept;\n if (p.hintLevel==0) {intercept=.65} else if (p.hintLevel==1) {intercept=1.27} else {intercept=1.81}\n var clozeProbability =p.stim.tags ? (p.stim.tags.clozeProbability || 0) : 0;\n var sentenceWeight =p.stim.tags ? (p.stim.tags.sentenceWeight || 0) : 0;\n p.y = intercept +\n .867 * pFunc.logitdec(\n p.overallOutcomeHistory.slice(Math.max(p.overallOutcomeHistory.length-60,1),\n p.overallOutcomeHistory.length), .9476214) +\n 3.1 * pFunc.recency(p.stimSecsSinceLastShown, .2397691) +\n 1.64 * pFunc.recency(p.responseSecsSinceLastShown, .01779432) +\n .0823*Math.log(parseFloat(clozeProbability))+\n -.0722*Math.log(parseFloat(sentenceWeight))+\n -.50* Math.log(p.answerText.length)+.14 * arrSum(p.stimOutcomeHistory) -.19 * arrSum(errlist(p.stimOutcomeHistory));\n p.probability = 1.0 / (1.0 + Math.exp(-p.y)); \n return p\n"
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


## unitModes 

### 'distance' using function `selectCardAndHintClosestToOptimalProbability`
Pick the item closest to optimal probability, where distance is measured in logit units (which solves problems with probability having a cieling).

### 'thresholdcieling' using function `selectCardAndHintBelowOptimalProbability` 
Pick the item closest to the optimal probability, but below

## Available calculateProbability functions

### `pFunc.mul(m1, m2)`

- Initializes a variable to 0 for storing the sum.
- Determines the length of the first array.
- Loops through each element in both arrays.
  - Multiplies the corresponding elements from each array.
  - Adds the product to the sum.
- Returns the sum.

---

### `pFunc.logitdec(outcomes, decay)`

- Checks if an array of `outcomes` exists.
- Inverts the `outcomes` array so that incorrect responses are marked with 1s and correct responses with 0s.
- Adds a '1' to the beginning of both arrays.
- Performs specialized multiplication operations on both arrays, factoring in the decay value.
- Calculates the natural logarithm of the ratio of these specialized multiplications.
- Returns the calculated value.

---

### `pFunc.recency(age, d)`

- Checks if `age` is zero.
  - If yes, returns 0.
  - Otherwise, raises \(1 + \text{age}\) to the power of \(-d\).
- Returns the calculated value.

---

### `pFunc.quaddiffcor(seq, probs)`

- Multiplies each element in the sequence array (`seq`) by the square of the corresponding element in the probabilities array (`probs`).
- Adds up these products.
- Returns the sum.

---

### `pFunc.quaddiffincor(seq, probs)`

- Inverts the sequence array (`seq`) so that incorrect responses are marked with 1s and correct responses with 0s.
- Multiplies each resulting element by the square of the corresponding element in the probabilities array (`probs`).
- Adds up these products.
- Returns the sum.

---

### `pFunc.linediffcor(seq, probs)`

- Multiplies each element in the sequence array (`seq`) by the corresponding element in the probabilities array (`probs`).
- Adds up these products.
- Returns the sum.

---

### `pFunc.linediffincor(seq, probs)`

- Inverts the sequence array (`seq`) so that incorrect responses are marked with 1s and correct responses with 0s.
- Multiplies each resulting element by the corresponding element in the probabilities array (`probs`).
- Adds up these products.
- Returns the sum.

---

### `pFunc.arrSum(arr)`

- Initializes a variable to 0 for storing the sum.
- Loops through each element in the array.
  - Adds each element to the sum.
- Returns the sum.

---

### `pFunc.errlist(seq)`

- Inverts the sequence array (`seq`) so that incorrect responses are marked with 1s and correct responses with 0s.
- Returns a new array with these inverted values.

---

## 📚 See Also

- **[Quick Start: Content Creation](Quick-Start-Content-Creation)** - Beginner-friendly guide
- **[Content Creation Overview](Content-Creation-and-Posting)** - Complete TDF reference
- **[Assessment Sessions](assessmentsession-(assessment-units))** - Fixed-order tests and quizzes
- **[Learning Algorithms Reference](Learning-Algorithms-Reference)** - Probability model and unitMode selection details
- **[Trial Types Reference](Trial-Types-Reference)** - Understanding d, t, s, m, n, i, f trial types
- **[Stimulus Files](Stimulus-files-(content))** - Question content and media
- **[Delivery Parameters](Content-Creation-and-Posting#deliveryparams)** - Timing and feedback settings
- **[Audio & Speech Settings](Audio-and-Speech-Settings)** - Configure speech recognition and text-to-speech
- **[Settings.json Reference](Settings-json-Reference)** - Runtime configuration reference
- **[Troubleshooting](Troubleshooting)** - Canonical issue triage
- **[FAQ](FAQ)** - Common questions and troubleshooting

---

**Questions?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).
