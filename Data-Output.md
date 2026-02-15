# Data Output & Reports

**Last Updated:** 2025-01-12 | **For:** Teachers, Researchers, Administrators | **Level:** Advanced

---

## 📋 Overview

Content owners can download detailed information on their students as indicated below. This is used mostly for experiments, as teachers have access to summary reports for grading.

**Where to download:** Admin panel → Data Download section (see [Admin Reference](Admin-Reference#data-download))

---

## Output of student data in DataShop format
  \* indicates fields are outputted for instruction screen trials and instruction units, while assessment sessions and learning session trials (after the instructions) produce the whole list of values.  "CF" in a name is the DataShop standardized method for adding new fields not in DataShop format already, but old fields should be used in preference in consulation with Pavlik on a case by case basis. DataShop format is specified here: https://pslcdatashop.web.cmu.edu/help?page=importFormatTd

  | Column Header | Default | Example Value | Explanation |
  |---------------|---------|---------------|-------------|
  |* **Anon Student Id**|na|imrryr@gmail.com |Student login id
  |* **Session ID**|integer|4|Integer counting which use of the tdf for the student (4 is the 4th time a student uses the tdf)
  |* **Condition Namea**|na|xyz.json   |Filename for tdf
  |* **Condition Typea**|'tdf file'   |'tdf file'   |DataShop required
  |* **Condition Nameb**|0|2   |Integer indicating long-term retention condition for this student
  |* **Condition Typeb**|'xcondition'   |DataShop required
 |**Condition Namec**|d(schedCondition, '')    |Assessment session provides data on \<assessmentsession> \<unit> condition, i.e. group and template number
 |**Condition Typec**|'schedule condition' |DataShop required
 |**Condition Named**|d(lasta.guiSource, '')|Mode of input for the trial (button, keypress, timeout)
 |**Condition Typed**|'how answered'   |DataShop required
 |* **Level (Unit)**|unitNum|Integer sequence value for the unit
  |* **Level (Unitname)**|d(unitName, '')   |Proper name for the unit
 |**Problem Name**|  |Text of [**item**](#itemDef) or filename of [**item**](#itemDef)
 |**Step Name**|stepName   |Problem Name preappended with the count for the [**item**](#itemDef) for the student
  |* **Time**|d(lastq.clientSideTimeStamp, 0)   |Time that a trial starts as measured on the client
 |**Selection**|''   |DataShop required
 |**Action**|''   |DataShop required
 |**Input**|d(lasta.answer, '')   |What the student input, for matching with CF (Correct Answer) below to check correctness
 |**Outcome**|d(outcome, null), //answerCorrect recoded as CORRECT or INCORRECT   |Used by DataShop to for scoring, HINT is also allowable, but not implemented
 |**Student Response Type**|isStudy ? "HINT_REQUEST" : "ATTEMPT", // where is ttype set?   |Used by DataShop to for scoring
 |**Student Response Subtype**|d(lasta.qtype, '')  |DataShop required
 |**Tutor Response Type**|isStudy ? "HINT_MSG" : "RESULT", // where is ttype set?   |Used by DataShop to for scoring
 |**Tutor Response Subtype**|''   |DataShop required
 |**KC (Default)**|  |The [**item**](#itemDef) KC, corresponds to verbatim repetitions
 |**KC Category(Default)**|''   |DataShop required
 |**KC (Cluster)**|kcCluster   |The grouping KC, used by models to indicate related [**item**](#itemDef)s
 |**KC Category(Cluster)**|''   |DataShop required
 |**CF (GUI Source)** | d(lasta.guiSource,'')   |seems redundant with Condition name D???
 |**CF (Audio Input Enabled)** | lasta.audioInputEnabled   |Was the student in SR mode
 |**CF (Audio Output Enabled)** | lasta.audioOutputEnabled   |Was the student in TTS mode
 |**CF (Display Order)**|d(lastq.questionIndex, -1)|Order of the trials within a unit
 |**CF (Stim File Index)**|d(lastq.clusterIndex, -1)|The integer value of the cluster for the [**item**](#itemDef)|
 |**CF (Set Shuffled Index)**|d(lastq.shufIndex, d(lastq.clusterIndex, -1)), //why?|Can't figure out why this is needed|
 |**CF (Alternate Display Index)**|d(lastq.alternateDisplayIndex, -1)|Index of the alternate display selected from within the same stim for presentation (used for work with paraphrases where the content is equivalent).|
 |**CF (Stimulus Version)**|whichStim|Which [**item**](#itemDef) of a cluster is displayed|
 |**CF (Correct Answer)**|correctAnswer|If a drill or test, this is the correct answer to the [**item**](#itemDef)|
 |**CF (Correct Answer Syllables)**|currentAnswerSyllablesArray|For text responses, this is the response segmented into syllables, comma delimited|
 |**CF (Correct Answer Syllables Count)**|currentAnswerSyllableCount|For text responses, this is the count of syllables in the response|
 |**CF (Display Syllable Indices)**|currentAnswerSyllableIndices|For text responses, this is the indexes of syllables given as hints|
 |**CF (Overlearning)**|d(lastq.showOverlearningText, false)|For thresholdCieling and distance \<learningsession>s this indicates the student is practicing with all [**item**](#itemDef)s above the critereon for selection|
 |**CF (Response Time)**|d(lasta.clientSideTimeStamp, 0)|The time corresponding to when CF (End Latency) is recorded|
 |**CF (Start Latency)**| history.stimulusduration|How long it takes from the start of the trial until the student begins typing a response|
 |**CF (Response Latency)**|history.responseduration|How long it takes from when a student begins typing a response to when they finish or hit ENTER||
 |* **CF (Review Latency)**|history.feedbackduration|How long they spent on the review opportunity, study trial, study screen, or study unit|
 |**CF (Review Entry)**|d(lasta.forceCorrectFeedback, ''),| feedback provided from \<forceCorrection> when turned on|
 |**CF (Button Order)**|d(lasta.buttonOrder, ''),|Order of buttons displayed to student for button interfaces|
 |**CF (Note)**|d(note, '')| Error logging notes|
 |* **Feedback Text**||The text or filename (e.g. image or sound location) of the feedback|

- CF_Self_Paced_Pretrial: the time between start of a trial and the user clicking to begin audio playback
- CF_Self_Paced_Posttrial: the time between answering a question and the user clicking to begin second audio playback (defaults to -1 on correct answer or in assessment sessions or if `allowuserdelayaudioplayback` is false)


---


## 📚 See Also

- **[Admin Reference](Admin-Reference)** - Administrative features including data download
- **[Quick Start: Content Creation](Quick-Start-Content-Creation)** - Beginner-friendly guide
- **[Content Creation Overview](Content-Creation-and-Posting)** - Creating lessons and assessments
- **[Learning Sessions](learningsession-(learning-units))** - Adaptive learning configuration
- **[Assessment Sessions](assessmentsession-(assessment-units))** - Tests and quizzes
- **[Settings.json Reference](Settings-json-Reference)** - Runtime configuration reference
- **[Troubleshooting](Troubleshooting)** - Canonical issue triage
- **[FAQ](FAQ)** - Common questions and troubleshooting

---

**Questions?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).
