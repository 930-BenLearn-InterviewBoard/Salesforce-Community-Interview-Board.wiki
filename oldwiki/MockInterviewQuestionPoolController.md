**MockInterviewQuestionPoolController.**


Used in:
* Aura Components:
* > MockInterviewQuestionPool.

Methods:
* getQuestionPool: returns a list of questions for a particular Meeting.
> * Input String Id of the meetind
> * Returns List of Interview_Question__c.

* deleteQuestions: Delete input list of questions from Interview_Question__c (Question-Meeting junction)
> * Input: Id[] idList. List of Interview_Question__c IDs.
> * Void Return.