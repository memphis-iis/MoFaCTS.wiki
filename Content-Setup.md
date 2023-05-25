To setup some content for students, yourself, or someone else, you must create 2 files, a TDF and a stimulus file. 

## TDF files


1. \<setspec> parameters

    As a [**teacher**](#teacherDef) I want to be able to create a module in a [**tdf**](#tdfDef) that has certain features (qualitative and quantitative) for 1 or more subsequent units

    1. Given a teacher, [**teacher**](#teacherDef) designates a tdf file 

        * And \<setspec> is designated
       
| Fields | Default | Explanation | Reqd |
|--------|---------|------------|----------|
| \<name> |n/a  |Short name| yes
| \<lessonname> | n/a |Full name, punctuated as needed
| \<userselect> | False | True indicates the tdf should be displayed on the main profile page
| \<stimulusfile> | na  | Filename for corresponding stimulus list for tdf
| \<lfparameter> | 1  | set from 0 to 1 which indicates the percentage of the response characters for string responses that need to be correct. For example if the response is feemure and the answer is femur, the edit distance is 2, and the max length is 7 for the 2 words, so that mean score is 5/7 correct, and the item will be marked wrong if the lfparameter is grater than .714. The logic is that the lf parameter is the % of the word you must get correct to be marked close enough.
| \<simTimeout> | integer >0 | How many milliseconds simulation takes per simulated test
| \<simCorrectProb> | range from 0 to 1 | Chance that each simulated trial is correctly responded to
| \<speechAPIKey> | n/a | Google SR API key
| \<audioInputEnabled> | False | Whether SR is available |no
| \<audioInputSensitivity> |  | Setting for microphone gain. Has a default value of 20. Varying it could potentially improve speech-to-text accuracy. Its value can vary between 0 and 60. | no
| \<speechIgnoreOutOf GrammarResponses> | True | Boolean, whether to ignore and force users to try again if we transcribe a response not within the answer set of a tdf while using speech to text. autostopTranscriptionAttemptLimit controls how many times this is attempted for unit in delivery params.
| \<speechOutOf GrammarFeedback> | "Not a possible response." | Message to display if an answer not in the answer set is transcribed from speech recognition in the case that speechIgnoreOutOfGrammarResponses is set to true
| \<enableAudio PromptAndFeedback> |False| Boolean to enable/disable text to speech | no
| \<audioPrompt SpeakingRate> | 1 |Value from 0.1 to 2 for the speed of text to speech. Acts as percentage relative to 1
| \<textToSpeechAPIKey> |n/a  | Google TTS API key
| \<shuffleclusters> |n/a  | Allows shuffling within groups of n clusters, specified as x-y, each of which is shuffled as a unit, and replaced in the sequence. ranges may overlap as process is 1 by 1
| \<experimentTarget> |n/a  | location of no login link for tdf directly for experiments. Format is mofacts.optimallearning.org/experiment/experimentTarget 
| \<swapclusters> | n/a | Allows shuffling of groups of clusters, the n groups are shuffled, as specified by non-overlapping ranges. Shuffling the n groups occurs simultaneously. e.g. 0-3 4-6 7-9 indicates  3 groups and can result in 6 possible orders, groups 1,2,3; groups 1,3,2; 2,1,3; 2,3,1; 3,1,2; 3,2,1
| \<randomizedDelivery> |n/a  | This is the count for how many retention interval conditions the tdf contains. It requires a unit of the tdf to have retention interval marks equal to the count in a unit as follows: <br>\<deliveryparams><br>&nbsp;&nbsp;\<lockoutminutes># of minutes here</lockoutminutes><br></deliveryparams>
| \<prestimulusDisplay> |n/a | String for the intertrial prompt before each trial (duration specificied in delivery params) 
          
     Then the \<units> will be provided with these parameters

1. \<unit> parameters

    As a [**teacher**](#teacherDef) I want to be able to create a unit in a [**tdf**](#tdfDef) of content where the unit has certain features (qualitative and quantitative.)

    1. Given a teacher, [**teacher**](#teacherDef) designates a unit <unit> of content in a tdf file 

        * And \<unit> is designated with values
        
| Fields | Default | Explanation |
|--------|---------|------------|
| \<unitname> | n/a | For tracking of data
| \<unitinstructions> |n/a  | Displayed with continue button
| \<buttonorder> | fixed | Fixed or random order of the buttons for all trials for this unit (avoids hardcoding in stimuli)
| \<deliveryparams> | n/a | Set of values described below related to content delivery
| \<buttontrial> | False | Whether the trials are displayed on the button interface if it is a learning session
| \<assessmentsession> | n/a  | Set of values describing unit if it is a designed pattern of trials (not optimization), this is one of two current fundamental types of units.
| \<learningsession> |n/a  | Set of values describing control by a selection algorithm, the other fundamental type of unit.
| \<buttonOptions> |n/a  | If option for \<buttontrial> is true, this is a comma delimited list of possible options
| \<instructionminseconds> | 0 | This is the mininmum time the student may may view the instructions (to better ensure reading)
| \<instructionmaxseconds> | 0 (which implies no maximuum) | This is the maximuum time the student may may view the instructions (to standardize instruction)
| \<turkemailsubject> | n/a  | Subject heading for the Amazon Turk message that reminds students to come back to practice the susequent unit later.
| \<turkemail> |n/a  | Contents of email
| \<turkbonus> |n/a  | Amount of the Amazon Turk bonus triggered if unit is reached
| \<picture> |n/a  | image presented with the unit instructions
     Then the **trials** will be provided with these parameters

add deliveryParam resetStudentPerformance to any unit where you want the user's displayed progress to be reset.historical data is preserved.

1. Trial delivery \<unit> parameters

    As a [**teacher**](#teacherDef) I want to be able to create a unit in a [**tdf**](#tdfDef) of content where each trial has certain features (qualitative and quantitative.)

    1. Given a teacher, [**teacher**](#teacherDef) designates a unit <unit> of content in a tdf file with either an \<learningsession> or an \<assessmentsession>

        * And \<deliveryparams> is designated with values
        
| Fields | Default | Explanation |
|--------|---------|------------|
| \<showhistory> | false| enables scrolling history during practice
| \<forceCorrection> | false| forces the student to type the correct response after feedback
| \<scoringEnabled> | isLearningSession| enables or disables scoring in \<learningsession>
| \<purestudy> | 0| time in ms the system presents the [**item**](#itemDef) when it is a study only trial
| \<initialview> | 0| see TwoPartStim.json and TwoPartOptim.xml, allows 2 stimuli parts for an [**item**](#itemDef), the first of which is shown for initialview ms
| \<drill> | 0| time in ms the system waits before timeout, resets for each keypress to prevent timeouts during responding
| \<reviewstudy> | 0| time in ms the system presents the [**item**](#itemDef) after failure in a drill
| \<correctprompt> | 0| time in ms the system presents the "you got it right" message for the correct response, this is the delay after a correct response before the next trial begins
| \<skipstudy> | false| if true study trials can be skipped by pressing the spacebar
| \<lockoutminutes> | 0| the number of minutes that must be waited before the system allows the student to proceed, at which point the \<turkemail> is triggered if present; may occur multiple times as triggered by \<randomizedDelivery> option in \<setspec>
| \<fontsize> | 3| CSS font size (second part of a tag that is one of h1-h6)
| \<numButtonListImageColumns> | 2| if using buttonimages, this is how many columns to display
| \<correctscore> | 1| amount score increases for correct response
| \<incorrectscore> | 0| amount score decreases for incorrect response
| \<practiceseconds> | 0| the duration of practice for a \<learningsession>, the time after instructions during the unit
| \<autostopTimeoutThreshold> | 0| number of sequential trials that have timed out that triggers return to module select screen
| \<autostopTranscriptionAttemptLimit> | 3| try to transcribe a response this many times before giving up and forcing a default answer (first button in button trial or FORCEDINCORRECT for text input)
| \<timeuntilaudio> | 0| pause before audio plays before study, drill, or test trials
| \<timeuntilaudiofeedback> | 0| pause before feedback (review study) audio plays
| \<prestimulusdisplaytime> | 0| duration of the \<prestimulusDisplay> that is defined in the \<setspec> in ms
| \<forcecorrectprompt> | ''| if \<forceCorrection>==true then this is the prompt given to the student
| \<forcecorrecttimeout> | 0| If \<forceCorrection>==true then this is the duration before timeout (works like drill timer)
| \<studyFirst> | false| if in \<learningsession> give a study trial instead of drill the first time for each [**item**](#itemDef)
| \<checkOtherAnswers> | false| when true this will cause it to do check if the response exactly matches other in set resposes (in case responses are similar you need this), and mark it incorrect even if it close match to the orginal (within lfparameter threshold)
| \<feedbackType> | simple | Simple (feeedback that presents just the correct response the student was expected to type) is available for all practice, and refutational (feedback that disambiguates the student incorrect response from the correct response, pregenerated with Andrew Olney's plugin) and dialogue (a short chat about the confusion shown by the student's incorrect response, also from Olney subsystems) are possible for cloze.
| \<allowFeedbackTypeSelect> | false| This allows users to set the feedbackType above by selecting an option on profile (note they could still choose one and it would be ignored if not set to true)
| \<falseAnswerLimit> | 9999999     | The number of incorrect responses provided for each button trial from incorrectResponses array in [**item**](#itemDef)s or buttonOptions in unit declaration.  This can be used to select a subset of button options basically.  

     Then the **trials** will be provided with these parameters

1. Learning unit creation

    As a [**teacher**](#teacherDef) I want to be able to create a unit in a [**tdf**](#tdfDef) of the type \<learningsession>

    1. <a id="932a6db8-dd1a-4120-aa75-a7f523f627ad"></a> Given a teacher designates a unit \<unit> of content in a tdf file with the \<learningsession> tag

        * And the following required tags are specified for the \<unit>:
          * \<deliveryparams>
        * And the following required tags are specified for the \<learningsession>:
          * \<clusterlist> this is a consecutive list of x-y pairs indicating the sequential chunks of clusters (all stimuli in each cluster are always used in learning sessions), e.g. 0-6 12-17 would indicate the first 7 items, followed by items 13 to item 18. The example 12-17 0-6 is invalid, since it is nonsequntial
          * \<unitMode> this is one of several possible stimulus selection algorithms that specifies a method to select the next item to display for the learning session. threshold ceiling, distance, highest, and unspecified (default) are current options
          * \<calculateProbability> this is a javascript code block that may define fucntions, but must ultimately return a value, p (typically a probability), that may be used in the selection algorithms. The code block will have acces to a variety of state and history information for the user. The rather voluminous list of variables available is listed in the unitEngine.js file in the  calculateSingleProb function. 

| Description | Variable | Assignment | Explanation |
| --- | --- | --- | --- |
| Current Indices | p.clusterIndex | cardIndex | The current index of the cluster. |
| | p.stimIndex | stimIndex | The current index of the stimulus. |
| | p.hintLevel | hintLevel | The current hint level. |
| | p.pFunc | pFunc | The current probability function. |
| Top-level metrics | p.userTotalResponses | cardProbabilities.numQuestionsAnswered | The total number of questions answered by the user. |
| | p.userCorrectResponses | cardProbabilities.numCorrectAnswers | The total number of correct answers given by the user. |
| Instruction metrics | p.instructionQuestionResult | card.instructionQuestionResult | The result of the instruction question. |
| Card/cluster metrics | p.questionSuccessCount | card.priorCorrect | The count of successful questions. |
| | p.questionFailureCount | card.priorIncorrect | The count of failed questions. |
| | p.questionTotalTests | p.questionSuccessCount + p.questionFailureCount | The total number of question tests. |
| | p.questionStudyTrialCount | card.priorStudy | The count of study trials for the question. |
| | p.questionSecsSinceLastShown | elapsed(card.lastSeen) | Seconds since the question was last shown. |
| | p.questionSecsSinceFirstShown | elapsed(card.firstSeen) | Seconds since the question was first shown. |
| | p.questionSecsPracticingOthers | secs(card.otherPracticeTime) | Seconds spent practicing other questions. |
| Stimulus/cluster-version metrics | p.stimSecsSinceLastShown | elapsed(stim.lastSeen) | Seconds since the stimulus was last shown. |
| | p.stimSecsSinceFirstShown | elapsed(stim.firstSeen) | Seconds since the stimulus was first shown. |
| | p.stimSecsPracticingOthers | secs(stim.otherPracticeTime) | Seconds spent practicing other stimuli. |
| | p.stim | stimCluster.stims[stimIndex] | The current stimulus. |
| | p.stimSuccessCount | stim.priorCorrect | The count of successful stimuli. |
| | p.stimFailureCount | stim.priorIncorrect | The count of failed stimuli. |
| | p.stimStudyTrialCount | stim.priorStudy | The count of study trials for the stimulus. |
| | p.stimResponseText | stripSpacesAndLowerCase(answerText) | The response text for the stimulus, with spaces removed and converted to lowercase. |
| | p.answerText | answerText.replace(/./g, '_') | The answer text with all characters replaced by underscores. |
| Response metrics | p.resp | cardProbabilities.responses[p.stimResponseText] | The response object for the current stimulus response text. |
| | p.responseSuccessCount | p.resp.priorCorrect | The count of successful responses. |
| | p.responseFailureCount | p.resp.priorIncorrect | The count of failed responses. |
| | p.responseOutcomeHistory | JSON.parse(JSON.stringify(p.resp.outcomeStack)) | The outcome history of the response, deep-copied. |
| | p.responseSecsSinceLastShown | elapsed(p.resp.lastSeen) | Seconds since the response was last shown. |
| | p.responseStudyTrialCount | p.resp.priorStudy | The count of study trials for the response. |
| Cluster metrics | p.clusterPreviousCalculatedProbabilities | JSON.parse(JSON.stringify(card.previousCalculatedProbabilities)) | The previously calculated probabilities for the cluster, deep-copied. |
| | p.clusterOutcomeI'm sorry for the previous message being cut off. Here's the continuation of the table:

```markdown
| | p.clusterOutcomeHistory | JSON.parse(JSON.stringify(card.outcomeStack)) | The outcome history of the cluster, deep-copied. |
| Stimulus metrics | p.stimPreviousCalculatedProbabilities | JSON.parse(JSON.stringify(stim.previousCalculatedProbabilities)) | The previously calculated probabilities for the stimulus, deep-copied. |
| | p.stimOutcomeHistory | JSON.parse(JSON.stringify(stim.outcomeStack)) | The outcome history of the stimulus, deep-copied. |
| | p.overallOutcomeHistory | Session.get('overallOutcomeHistory') | The overall outcome history from the session. |

      // Current Indices
      p.clusterIndex = cardIndex;
      p.stimIndex = stimIndex;
      p.hintLevel = hintLevel;
      p.pFunc = pFunc

      // Top-level metrics
      p.userTotalResponses = cardProbabilities.numQuestionsAnswered;
      p.userCorrectResponses = cardProbabilities.numCorrectAnswers;
      
      // Instruction metrics
      p.instructionQuestionResult = card.instructionQuestionResult;

      // Card/cluster metrics
      p.questionSuccessCount = card.priorCorrect;
      p.questionFailureCount = card.priorIncorrect;
      p.questionTotalTests = p.questionSuccessCount + p.questionFailureCount;
      p.questionStudyTrialCount = card.priorStudy;
      p.questionSecsSinceLastShown = elapsed(card.lastSeen);
      p.questionSecsSinceFirstShown = elapsed(card.firstSeen);
      p.questionSecsPracticingOthers = secs(card.otherPracticeTime);

      // Stimulus/cluster-version metrics
      p.stimSecsSinceLastShown = elapsed(stim.lastSeen);
      p.stimSecsSinceFirstShown = elapsed(stim.firstSeen);
      p.stimSecsPracticingOthers = secs(stim.otherPracticeTime);
      p.stim = stimCluster.stims[stimIndex];

      p.stimSuccessCount = stim.priorCorrect;
      p.stimFailureCount = stim.priorIncorrect;
      p.stimStudyTrialCount = stim.priorStudy;
      const stimAnswer = stimCluster.stims[stimIndex].correctResponse;
      let answerText = Answers.getDisplayAnswerText(stimAnswer).toLowerCase();
      p.stimResponseText = stripSpacesAndLowerCase(answerText); // Yes, lowercasing here is redundant. TODO: fix/cleanup
      const currentStimuliSetId = Session.get('currentStimuliSetId');
      answerText = answerText.replace(/\./g, '_');
      p.answerText = answerText;

      if (probFunctionHasHintSylls) {
        if (!stimCluster.stims[stimIndex].syllables) {
          console.log('no cached syllables for: ' + currentStimuliSetId + '|' + answerText);
          throw new Error('can\'t find syllable data in database');
        } else {
          const stimSyllableData = stimCluster.stims[stimIndex].syllables;
          p.syllables = stimSyllableData.length;
          p.syllablesArray = stimSyllableData.syllables;
        }
      }
     
      p.resp = cardProbabilities.responses[p.stimResponseText];
      p.responseSuccessCount = p.resp.priorCorrect;
      p.responseFailureCount = p.resp.priorIncorrect;
      p.responseOutcomeHistory = JSON.parse(JSON.stringify(p.resp.outcomeStack));
      p.responseSecsSinceLastShown = elapsed(p.resp.lastSeen);
      p.responseStudyTrialCount = p.resp.priorStudy;

      p.stimParameters = stimCluster.stims[stimIndex].params.split(',').map((x) => _.floatval(x));

      p.clusterPreviousCalculatedProbabilities = JSON.parse(JSON.stringify(card.previousCalculatedProbabilities));
      p.clusterOutcomeHistory = JSON.parse(JSON.stringify(card.outcomeStack));

      p.stimPreviousCalculatedProbabilities = JSON.parse(JSON.stringify(stim.previousCalculatedProbabilities));
      p.stimOutcomeHistory = JSON.parse(JSON.stringify(stim.outcomeStack));
      console.log('stimOutcomeHistory', typeof p.stimOutcomeHistory, p.stimOutcomeHistory)
      if(typeof p.stimOutcomeHistory === 'string') {
        p.stimOutcomeHistory = p.stimOutcomeHistory.split(',');
      }

      p.overallOutcomeHistory = Session.get('overallOutcomeHistory');


Also: allow prob function to disable stim item in the probability function set p.available to false to disable it.

* And the following optional tags are specified for \<unit>:
  * \<buttonorder>
  * \<buttonOptions>
* And the following optional tags are specified for the \<learningsession>:
  * \<displayminseconds> ) 0 is default (which implies no minimum) This is the mininmum time the student may may use the learning session for before they may skip to the next unit by pressign continue (to ensure some practice)
  * \<displaymaxseconds> 0 is default (which implies no maximuum) This is the maximuum time the student may use the practice (to standardize practice amount for the unit)

      Then the **tdf** \<learningsession> unit  will be produced if a **student** uses the **tdf** (presumably made available by a **teacher**) long enough for the \<learningsession> unit to occur in the ordered sequence of units for the tdf.                  

1. Assessment, factorials designs, and survey unit creation

    As a [**teacher**](#teacherDef) I want to be able to create a unit in a [**tdf**](#tdfDef) of the type \<assessmentsession>

    1. Given a teacher designates a unit \<unit> of content in a tdf file with the \<assessmentsession> tag

        * And the following required tags are specified for \<unit>:
          * \<deliveryparams>
        * And the following required tags are specified for \<assessmentsession>:
          * \<conditiontemplatesbygroup> see below
          * \<initialpositions> a list of the positions of the stimuli repetitions after the templating is applied.  The key information here is the start location of each of the template repetitions. the template itself allow inference of the other positions, but the software requires them (it serves as a logic checksum for the schedule)
          * \<randomizegroups> not used in recent memory (could be removed)
          * \<clusterlist> this is a consecutive list of x-y pairs indicating the sequential chunks of clusters, e.g. 0-6 12-17 would indicate the first 7 items, followed by items 13 to item 18. The example 12-17 0-6 is invalid, since it is nonsequntial
          * \<permutefinalresult> this has identical structure, but it means that as a last step in creating the sequence (which is saved to the unitstate for that tdf for that user) each of these regions is randomly ordered individually, then the regions (chunks) are pasted back in order. Again, then chunk sequence can't be reordered, only the sequence within chunks is randomized to complete the schedule for the unit
          * \<assignrandomclusters> this causes the assessment session, as a first step in making the schedule, to rerandomize the clusters (typically they are first randomized globally in the setspec which makes them random during the initial unit). To do random assignment for subsequent units this is needed because often subsequent units need to be randomized relative to initial units. for example in a pretest,learning, posttest design, you might need 3 randomization of the order
        * And the following required tags are specified for \<conditiontemplatesbygroup>:
          * \<groupnames> letters to indicate the names of conditions of practice applying to sequences of item or cluster practices
          * \<clustersrepeated> this is how many time each cluster is repeated, it is the template length for each of the groupnames
          * \<templatesrepeated> this is how many templates there are for each groupname (each containing )
          * \<groups> this is a list for each group of a,b,c,d (4 csv values) for each trial within each repetition of each groupname. The first value is the stimulus item within the cluster (0 indexed) with r indicated a random index. The second value is the dispay mode, e.g. f is standard text responses, b is a button trial. The third value is the whether t, d, or s for a test without feedback, test with feedback, or feedback only. The 4th value is the 0 index location of this trial within the "template" for example 2,f,d,0 2,f,d,18 2,f,d,36 indicates 3 fill in trials for the 3rd stimulus in the cluster with the second trial 18 trials after the first and the third 18 trials after the second 
        * And the following optional tags are specified for \<unit>:
          * \<buttonorder>
          * \<buttonOptions>          
        * And the following optional tags are specified for \<assessmentsession>:
          * \<randomchoices> the random index mentioned in \<groups> above

      Then the **tdf** \<assessmentsession> unit  will be produced if a **student** uses the **tdf** (presumably made available by a **teacher**) long enough for the \<assessmentsession> unit to occur in the ordered sequence of units for the tdf.      




## Stimulus files

## Using the content generation
---