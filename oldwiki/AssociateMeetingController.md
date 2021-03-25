**AssociateMeetingController.**

Used in:
[AssociateMeetings](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/AssociateMeetings)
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


