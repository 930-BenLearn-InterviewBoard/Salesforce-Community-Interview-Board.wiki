**QuizSessionTriggerHelper.**

Related Trigger
* [QuizSessionTrigger](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizSessionTrigger)

Methods
* beforeUpdate
> * Input: List of Quiz_Session__c, Map of Quiz_Session__c records.
> * Summary: This method will go through and get a set of all unique user answers in the system and use them to make a map. Then, it will loop through and add a timestamp to all quiz answers that are not duplicates.

* afterUpdate
> * Input: List of Quiz_Question__c, Map of Quiz_Session__c records.
> * Summary: This method will go through and get a set of all unique user answers in the system and use them to make a map. Then, it will loop through and add a timestamp to all quiz answers that are not duplicates.