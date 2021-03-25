
![ERD for the org](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/blob/master/Interview-Board-Frontend-ERD.png)

# Objects
## Accounts
2 record types: Clients, and Batches
Batch_Client__c is a JUNCTION object between these types.

## Contacts
2 record types: Clients, and Associates.

## Meeting__c
5 Record types: Mock Interview, 1-on-1 Interview, Batch Interview, 1-on-1 Intervention, Batch Intervention.

## Interview_Questions__c
Junction object between Meeting__c and Question__c

Created manually in QuestionCreationController.

## Question__c
Holds questions for interviews/panels.

Created manually in QuestionCreationController.

## `Stack__c`
This represents a piece of knowledge (EG Javascript, C#, etc), and it is supposed to be assigned to a user. 

## `User_Stack__c`
Junction object between stacks and users.

## `Primary_Tech__c` `Sub_Tech__c` `Stack_Tech__c`
Recommend that these 3 objects be slated for removal. Primary/Sub techs should just reference Stack__c objects instead. Any references to stack/tech picklists should be redirected to Stack__c object lookups. If this functionality of dependency is required between techs & stacks, we recommend having a self relationship (potentially via a junction object) between stacks.

# Quizzes
Quiz Player: Holds details for players in the current Quiz Session. <br />
Quiz Question: Can be added as a new record, or can be imported via Data Import Wizard. Holds 4 quiz answer fields and a correct answer field. <br />
Quiz Answer: Junction Object to store the Quiz Player's answer to a Quiz Question.  Contains a score field that is used to calculate the Player's total score. <br />
Quiz Session: Can only have 1 active quiz session in the org. Stores the current phase the quiz is in (e.g. registration, Question, GameResults, etc.) and the current question that the quiz is on. <br />
Quiz Session Question: Junction object to keep track of quiz questions added to the quiz session.