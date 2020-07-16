**AssociateMeetingController.**

Used in:

* Aura Components:
> * UpcomingMeetings.
> * MockInterviewFlowLaunchHost.
> * MockInterviewPrepareWithFlowLaunch.
> * InterviewReview.

Methods:

* GetUpcomingMeetings: returns all future meetings the logged in associate is a participant of that aren’t mock interviews.
> * No input parameters
> * Returns List of Meeting__c.
* GetFutureMockInterviews: Return all Mocking interviews where the logged in associate is a participant.
> * No input parameters.
> * Returns List of Meeting__c.
* GetPastInterviews: returns all interviews that are completed, past their schedule time, and of interview batch and interview 1-1 record type
> * No input parameters
> * Returns List of Meeting__c.
* GetInterviewQuestions: Return all the questions linked to a particular interview. (Not used)
> * Input: String meeting Id.
> * Returns a List of Interview_Question__c.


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