**QuizAnswerTriggerHelper.**

Related Trigger
* [QuizAnswerTrigger](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizAnswerTrigger)

Methods
* beforeInsert
> * Input: List of Quiz_Question__c
> * Summary: This method will go through and get a set of all unique user answers in the system and use them to make a map. Then, it will loop through and add a timestamp to all quiz answers that are not duplicates.