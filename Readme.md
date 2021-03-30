This is the general readme about functionality contained in the project.
# Terminology
## Meetings
Meetings are Interviews and Interventions.
## Mock Panel
These are just collections of questions designed for use with your peers.

# Main functionality
## Interview Board Administration (Internal App)
This is where administrators (trainers) go to perform administrative duties. It has two tabs.
### Interview Questions Tab
You can view the responses to a mock interview in the standard salesforce way in this tab.
### Administration Tab
This tab contains more tabs in order to do administrative duties.


#### Meetings
In this tab, you can create mock interviews and assign them to associates. You can also look at all mock interviews assigned to an associate. You can assign a meeting to an entire batch, and you can now have meetings with specific time frames. 

#### Associates
In this tab, you can create associates, search associates, and view meetings (upcoming and completed).

#### Questions
You can create questions in this tab.

#### Interests
????

#### Question Pool
In this tab, you can view all the questions, look at the responses, delete questions, add questions to meetings, and lock/unlock questions. 

#### Sync
This tab allows you to load mass data of various types into the org. You can load example meetings, associates, batches, questions, question responses quickly for UAT, or you can load data from the mock caliber API to simulate the production environment. You can change the API endpoint for Caliber in the SyncUtilityClass, (and probably add some credentials somewhere) and then it will load production data instead.

#### Assign Stack
This tab allows you to assign tech stacks to associates. You can assign multiple stacks to one associate, or a stack to an entire batch.

#### Mock Interview Launcher
Once a mock interview is created, this tab will display questions from that interview and allow you to enter responses. Once all the questions are answered, and the user associated with the interview has an account, it will send an email to them.

#### Congratulations Board
On this tab, you can add an associate to the board. When a contact is selected, they're associated with a particular client and the date is set to today. It only displays associates for a rolling 7 days once they become selected. \
This tab provides some fun and congratulation to the trainer for doing a great job and getting associates selected while also tracking who gets selected.

## Quiz (Internal App)
This app is visible to associates, and this app is pretty similar to Kahoot. It allows you to answer questions and records your question answering speed.

### Home
This is the registration page, pulls all the information for the game. This is the only page you'll see while playing. 
Once you create a session, this page is populated. What you see changes based on the Phase field of the session. Only expects one Quiz Session record to exist. (On my org) there is currently an error: “Failed to validate Quiz app settings: No Quiz_Settings__mdt record found”. ????????????
### Quiz Answers
Typical Object tab. Create new, import, or change owner. ??????
Doesn't seem to work?
### Quiz Players
Saves the players that have registered for a certain session. You can create or import players, but you don't need to as they are created automatically.
### Quiz Questions
Allows you to create questions for different tech stacks.
* Typical Object tab. Create new, import, or change owner.
* The Quiz Question object has fields containing the text of four possible answers and a field that identifies the correct answer. The actual body of the question is contained in the Label field, but it doesn’t seem to be accessible from the record detail page or when you manually create a new record.
Once you navigate to a record page, there is a Question Creation wizard. You can use it to make quiz questions. This wizard *does* allow you to fill out the Label field.

### Quiz Sessions
A session hosts a list of questions, and creates the QR code. Only one session at a time, and it is the container for the game.
* Once you navigate to a quiz session record page, there’s a component where you can select a question stack and select & sort questions for this session.

### Agenda
Search for sessions, then... ????????????
Not sure what this tab is for.

### Interview Questions
Typical Object tab. Create new or import. ??????
Not sure what this tab is for.

## InterviewForce
This is the community for external users (associates/trainees)

### Home
This tab allows you to see their upcoming meetings and their upcoming mock interviews.

### Prepare
This tab allows you to do mock panels in a specific skillset with specific subskills with a user-chosen number of questions. Once you create a mock panel, you can do questions and get scores on those questions.

### Review
This tab allows you to look at previous interviews that have completed. You can add questions to each interview. 

### Calendar
Create time slots for mock interviews, and associates can click on time slots to request mock interviews. 

### Profile
This tab allows you to see stacks, techs, and subtechs you've been assigned? ??????

### Challenges
This tab allows you to see challenges???

### Forum
This tab allows you to look at various questions by category, answer those questions, rate question answers, and view related questions.

### Quiz
This tab is pretty similar to Kahoot. After you register for quizzing, it lists the players you are quizzing with, and the leaderboard will display and rank you based on your points. The tab also allows you to answer questions and records your question answering speed.
