**completedInterviewController.**


Used in:
* Aura Components:
* > [CompletedInterviews.](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/CompletedInterviews)

Methods:
* getMeetings: Get a list from Meeting_participant__C where the participant has the input ID.  For any element of that list gets every Meeting__c (limit 1). If the status of the meeting is ""Completed"" add it to the return List"
> * Input: String Aid (Associate Id)
> * Returns List of Meeting__c.