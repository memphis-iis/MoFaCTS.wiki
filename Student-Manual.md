#Student’s Manual
    
##Strategy

### What is optimal learning? 
Optimal learning is achieved through mathematical algorithms that determine the most advantageous concept to practice next. These algorithms control the order of the questions presented in MoFaCTS and act to balance the level of difficulty of the practice session. Users will be presented less frequently with items answered correctly and more frequently with items answered incorrectly in order to maintain an optimal level of difficulty. This level of difficulty, roughly 70% accuracy, is neither too difficult nor too easy, ensuring students’ ability to continue progressing through the practice while still being appropriately challenged. 

### Testing vs. Studying
A common method of studying is rereading the material that will be tested on an assessment (e.g., exam, quiz, practical, etc.). Although common, this method is outperformed by testing oneself as a means of studying. The testing effect refers to the finding that explicit testing of material leads to better learning and retention than rereading the material, especially when looking at text learning. In MoFaCTS, each item acts as a test on that specific concept, therefore increasing retention on the material tested.

### What is the MoFaCTS system?
At a basic level, MoFaCTS functions similarly to studying using flashcards. Instead of the student having to make individual flashcards, choose the most important content to put on these flashcards, and decide the order in which to practice the cards, MoFaCTS takes care of those processes. MoFaCTS uses artificial intelligence (AI) to decide which “card,” or concept, you should practice next. This decision is made based on a number of factors, such as your previous correct and incorrect answers, or time and repetitions since you have seen a concept. The system also aims to balance difficulty during a practice session so that practice is neither too hard nor too easy. Students will find that questions or cards answered incorrectly will appear more frequently than concepts answered correctly. Those answered correctly will appear occasionally to ensure that the student remembers the answer and those answered incorrectly will appear more often until the system decides the student has learned the concept. The goal is to have the student perform at roughly 70% accuracy. At 70% accuracy, the student is answering enough questions correctly to continue progressing, but is still being challenged by the questions. After each question answered, the system adapts to maintain the 70% accuracy rate.
MoFaCTS, the Mobile Fact and Concept Training System, is an adaptive instructional system (AIS) based on the chunk theory that assumes learning chunks of information requires multiple trials. The main use of MoFaCTS is to help students learn concepts or facts. MoFaCTS runs in a web browser and is flexible enough for instructors to create the content that best suits their needs. The system is able to present multiple types of trials, such as multiple choice or cloze (fill in the blank), as well as present audio, video, or image stimuli. MoFaCTS can provide immediate feedback on incorrect answers. MoFaCTS uses data from the student’s time in the system to continuously update the algorithm that selects the optimal trial to present next. Data taken into consideration when updating the algorithm includes responses (correct and incorrect), response time, spacing, and forgetting. MoFaCTS also saves progress from previous sessions so that the student can pick up where they left off without having to begin the practice over again. Overall, the system is dynamic and flexible enough to handle both complex and simple circumstances and to fit the needs of experiments and classrooms alike.

### Student’s progress report
The progress report shows the student data in real time about their performance on a specific unit within MoFaCTS. Basic data shown is percentage correct, a count of trials completed, and time spent within the session. If a student has practiced the same trial multiple times, correctness on those repetitions will also be shown. The graph in the progress report shows an up to date correctness estimate of each trial practiced. If the student hovers their mouse over a particular bar on the graph, it will show the name of that trial and the percentage correct estimated for that trial. By looking at the progress report, the student can see how much of the content has been presented already, and which “cards” the system thinks the student has mastered.

### Issue Reporting
Anytime there is an issue or glitch in the system, the user has the ability to report that issue to the coding team. In the top right hand corner of the screen, the user will see a button that says “Report Error.” Clicking that button prompts a text box to open where the user can explain the error they experienced. The typed message will be sent to the coding team for further investigation and eventual solution.

### Types of testing
MoFaCTS allows for two main types of testing - multiple choice and short answer. Multiple choice trials can appear as standard multiple choice questions or true/false questions, or can be used to collect demographic information from the user. In multiple choice trials, the system displays two or more answer choices in a random order. If the question is answered incorrectly, feedback can be provided and the correct answer will be shown for a certain amount of time as specified by the tdf. In the case of multiple choice questions used to collect demographics, no feedback is shown as there is no correct or incorrect answer. Short answer trials are typically cloze questions, commonly known as fill in the blank sentences. The process of short answer trials is more complex as the system must now account for synonyms, spelling errors, and an overall greater amount of variability in the responses. However, the system can respond to incorrect answers in manners tailored to those specific errors. 

### Types of feedback
Feedback within MoFaCTS can vary depending on its level of complexity. The simplest form of feedback on an incorrect answer is providing the user with the correct answer for a specific amount of time as defined in the corresponding tdf. More complex feedback can provide explanations tailored specifically to the incorrect answer given. Refutations are a more recent addition to the system and serve to explain why the correct answer is correct in comparison to the incorrect answer given by the student.
TTS Feedback
You can enable text-to-speech feedback in two different ways: by clicking “Feedback only” or “All” as shown below. 

As the name suggests, when “Feedback only” is selected, only the feedback system will have audio outputs. When “All” is selected, each question within the chapter will be read out loud along with the corresponding feedback once you enter your answer. 
Speech Recognition

MoFaCTS allows students to answer questions and navigate through chapters using voice alone. To begin, navigate to your MoFACTS profile page. At the top of your screen, you will see an option to turn on/off speech recognition as shown below. 
If this is your first time using speech recognition, you will first need to set up an API key. To do this login to your Google account and navigate to your Google API credentials page. 
- Select the “Create Credentials” tab and click on “API Key” as shown below. 
- Copy your API key and return to your MoFACTS profile page. Make sure that speech recognition is turned on and click on the “Set up API Key” button. 
- The system will then prompt you to enter your API key as shown below. 
- Paste in your created API key and click “Save changes”. Once complete, speech recognition is now fully enabled.
- To use the speech recognition system, select a practice module and audibly say what you think is the correct answer to the given question. 

The system will then inform you that it’s processing your audio input. Once complete, it will tell you whether you were right or wrong and then automatically move to the next question. 

