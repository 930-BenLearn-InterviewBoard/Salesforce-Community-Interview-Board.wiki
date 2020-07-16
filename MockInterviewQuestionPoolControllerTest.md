**MockInterviewQuestionPoolControllerTest.**

Test class for MockInterviewQuestionPoolController. 

Methods:
* setup. Void, no param.  
> * Creates a Mock Interview Meeting (Meeting Object)
> * Creates Questions (Question Object)
> * Relates Questions to Meeting and insert the relation (Interview_Question__c Object)

* testGetQuestionPool. Void, no param.
> * Gets the Id of the test meeting created with the setup() method.
> * Calls the getQuestionPool() method and assert results.

* testDeleteQuestions. Void, no param.
> * Gets the list of Interview Questions created by setup() method.
> * Adds all the Record Ids of the Interview Questions except for 1 to a list.
> * Calls the deleteQuestions() method and assert results.

ADD LINK