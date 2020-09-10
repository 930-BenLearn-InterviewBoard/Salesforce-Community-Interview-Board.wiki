**MeetingUtility**

Used in:

* Classes:
> * VCCallendarControllerTest

Methods:

* createScheduledMeetings: creates mock meetings scheduled in google calendar
> * Input: Integer numberToCreate, the number of meeting to create
> * Return: List<Meeting__c>, a list of meetings created

* createTimeSlots: creates mock time slots not yet scheduled in google calendar nor requested by an associate
> * Input: Integer numberToCreate, the number of time slots to create
> * Input: String stack, the stack type of the time slots to create
> * Return: List<Meeting__c>, a list of time slots created


* createApprovals: creates mock time slots requested by an associate byt not yet scheduled in google calendar
> * Input: Integer numberToCreate, the number of time slots to create
> * Input: String stack, the stack type of the time slots to create
> * Return: List<Meeting__c>, a list of time slots created
