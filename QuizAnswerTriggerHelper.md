This class is called from QuizAnswerTrigger, and will be called in the context of before insert of a Quiz_Answer__c record. The parameter is a list of Quiz_Answer__c objects, which are passed from the trigger. From this list, you retrieve all the player ID's and put them in a set, as this will remove duplicates. Next, you create a map with these player Id's and the answers that already exist in the system, that is retrieved from answerService. 

Next, you go into the for loop and check for duplicate answers using the map you made. If it's a duplicate, nothing happens and an error is thrown. If not, the timestamp on the Quiz_Answer__c object is updated.

**AnswerQuestionTriggerHelper.**

Related Trigger
* [AnswerQuestionTrigger](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/AnswerQuestionTrigger)

Methods
* createComplete
> * Input: List of User_Stack__c
> * Summary: This Method goes through Stack->Stack Tech->Primary Tech->Sub Tech->Challenges and creates Completion records using the list of Challenges and List of Users to fill their respective fields in Completion__c 