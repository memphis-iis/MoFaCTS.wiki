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
5. **Minimum Distance and Probability**: Updates `currentMin` and the respective indices if the calculated distance (`dist`) is less than `currentMin`.

### 4. `selectCardAndHintBelowOptimalProbability` (Old: `findMaxProbCardThresholdCeilingPerCard`)

#### Logic:
1. **Initialization**: Initializes `currentMax` to 0 and sets indices for the cluster, stimulus, and hint level to -1.
2. **Card Filtering**: Similar to the other functions, it filters out cards that are either not usable or have been recently seen.
3. **Stimulus and Threshold/Ceiling**: For each valid card, the function iterates through its stimuli (`card.stims`). For each stimulus, it checks whether its `probabilityEstimate` falls between a lower threshold and an upper ceiling, the values of which could be dynamically determined or statically set.
4. **Maximum Probability within Bounds**: If the `probabilityEstimate` for a stimulus is higher than `currentMax` but within the defined bounds (threshold and ceiling), `currentMax` and the respective indices are updated.Also, initializes a `threshold` and `ceiling`.
2. **Card Filtering**: Filters cards based on usability and recent exposure.
3. **Probability, Threshold, and Ceiling Comparison**: Compares `probabilityEstimate` of each filtered stimulus to `currentMax`, but also checks against a predefined `threshold` and `ceiling`. Updates `currentMax` and indices if conditions are met.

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

