MeetingController.

Used in:
* Aura Components:
 > * MeetingCmp

Methods:
* getProfilePerm: Returns a Boolean Value determining whether the user has the custom permission assigned to their profile to the JavaScript Controller.
> * No input parameters.
> * Returns a Boolean Value.

* createEvent: Makes a REST Api Callout using the Google Calendar Api to create a new Google Meets meeting using parameters from the MeetingComponent.
> * Input: String meetId, String sum, DateTime startDate, DateTime endDate.
> * No Return Value

* createTimeslots: Creates a new meeting with a 'Available Time Slot' name to be replaced when an interviewer confirms an interview.
> * Input: DateTime startTime, DateTime endTime, String tStack.
> * Returns numTimeslot 

* getActiveStacks: Returns a List of Strings of stack picklist values depending on whether they are active.
> * No input parameters.
> * Returns a list of Strings named activeStacks

