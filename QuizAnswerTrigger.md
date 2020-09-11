This is a simple trigger that occurs before a Quiz_Answer__c record is inserted into the database. If the change made is a before insert trigger, it will then call upon the QuizAnswerTriggerHelper method beforeInsert, with the parameter Trigger.new.
**QuizAnswerTrigger.**

* Related Object
> * Quiz_Answer__c

* Called Apex Classes
> * (before insert)[QuizAnswerTriggerHelper](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizAnswerTriggerHelper): Used for inserting a timestamp on the quiz answer object if it is not a dupliacte answer.