This is the general readme about functionality contained in the project.
# Terminology
## Meetings
Meetings are Interviews, Interventions, and Panels.

# Main functionality
## Interview Board Administration (Internal App)
This is where administrators (trainers) go to perform administrative duties. It has two tabs.
### Administration Tab
This tab contains more tabs in order to do administrative duties.
#### Meetings
In this tab, you can create meetings and assign them to associates. You can also look at all meetings assigned to an associate. You can assign a meeting to an entire batch, and you can now have meetings with specific time frames.
#### Associates
In this tab, you can look at associate details, and upcoming and completed meetings for associates. 
#### Questions
You can assign questions to different meetings, and view questions associated with certain meetings. You can also create questions.
#### Interests
????
#### Question Pool
You can view all the questions, and then look at the responses to them. You can also delete questions here.
#### Sync
This tab allows you to load mass data of various types into the org. You can load example meetings, associates, batches, questions, question responses quickly for UAT, or you can load data from the mock caliber API to simulate the production environment. You can change the API endpoint for Caliber in the SyncUtilityClass, (and probably add some credentials somehwere) and then it will load production data instead.
#### Assign Stack
This tab allows you to assign tech stacks to associates. You can assign multiple stacks to one associate, or a stack to an entire batch.
#### Create Panel Question
????
### Interview Questions Tab
## Quiz
### Home
Once you create a session, this page is populated. What you see changes based on the Phase field of the session. Only expects one Quiz Session record to exist. (On my org) there is currently an error: “Failed to validate Quiz app settings: No Quiz_Settings__mdt record found”. ????????????
### Quiz Answers
Typical Object tab. Create new, import, or change owner. ??????
This object represents a single answer and is associated with a certain player and a certain question.
### Quiz Players
Typical Object tab. Create new, import, or change owner. ??????
### Quiz Questions
Typical Object tab. Create new, import, or change owner. ??????
The Quiz Question object has fields containing the text of four possible answers and a field that identifies the correct answer.The actual body of the question is contained in the Label field, but it doesn’t seem to be accessible from the record detail page or when you manually create a new record.
Once you navigate to a record page, there is a Question Creation wizard. You can use it to make quiz questions. This wizard *does* allow you to fill out the Label field.
### Quiz Sessions
Typical Object tab. Create new, import, or change owner. ????????????
Once you navigate to a record page, there’s a component where you can select a question stack and select & sort questions for this session.
### Agenda
Search for sessions, then... ????????????
### Interview Questions
Typical Object tab. Create new or import. ??????

## InterviewForce
This is the community for external users (associates/trainees)
### Home
This tab allows you to see their upcoming meetings and their upcoming mock interviews. ??????
### Prepare
This tab allows you to do request mock interviews and mock panels in a specific skillset with specific subskills with a user-chosen number of questions. In addition, you can see the upcoming mock interviews/panels that you just created. ??????
### Review
This tab allows you to look at previous mock interviews that have completed. ??????
### Calendar
This tab allows you to specify time slots you have available for meetings you request. ??????
### Profile
This tab allows you to see stacks, techs, and subtechs you've been assigned? ??????
### Challenges
This tab allows you to see challenges???
### Forum
This tab allows you to look at various questions and answers. ????????????