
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

## Stacks (NEED DB OBJ NAME)
Supposed to be assigned to a user

## User Stack (NEED DB OBJ NAME)
Junction object between stacks and users
** Problem with assigning stacks to user (need to create stack objects)

# Quizzes
Please fill in.