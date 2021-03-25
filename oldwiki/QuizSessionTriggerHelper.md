**QuizSessionTriggerHelper.**

Related Trigger
* [QuizSessionTrigger](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizSessionTrigger)

Methods
* beforeUpdate
> * Input: List of Quiz_Session__c, Map of Quiz_Session__c records.
> * Summary: This method will check to see, when a Quiz session record is updated, if it was changed to the registration phase, and if it was it would then set the next question to be the first question to ask in the session, aka going back to asking the first question again.

* afterUpdate
> * Input: List of Quiz_Question__c, Map of Quiz_Session__c records.
> * Summary: This method will first check to see if the phase has changed. If it doesn't, nothing happens, if it does it first checks to see if it shows the question results, if it does it will then calculate the scores for the players. If the phase is registration, it will delete all player and answer records being stored, setting the game back to a blank slate. Then, it will update the session.