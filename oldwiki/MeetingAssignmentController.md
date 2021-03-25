**MeetingAssignmentController**


Used in:

* Aura Components:
> * MeetingAssignment.

Methods:

> * getMeetings:
> > * Input: String batch, String participant
> > * Return: List<Meeting__c>
> > * Return a list of meetings based on component drop down entries batch-- represents the dropdown input for batch; will be a selected entry participant-- represents the dropdown input for participant.
> * getBatchNames
> > * Input: No Args
> > * Return: List<String>
> > * gather all available batches for dropdown propagation
> * getAssociates
> > * Input: String batchName
> > * Return: List<String>
> > * propagate a list of associates' names based on current batch selection



