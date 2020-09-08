**MeetingControllerTest.**

Test Class for MeetingController.

Methods:
* getAdminProfilePermTest. void, no param.
> * Creates a System Administrator profile user and then checks to see if they have access to the "AdminPermission" Custom Permission.
> * Calls the getProfilePerm() method as the System Admin and asserts results.

* getAssociateProfilePermTest. void, no param.
> * Creates an Associate profile user and then checks to see if they have access to the "AdminPermission" Custom Permission.
> * Calls the getProfilePerm() method as an Associate and asserts results.

* createEventsTest. void, no param.
> * Implements the createEventsMock class that makes a mock Api callout using premade Google Calendar Api Info. 
> * Calls the createEvent() method. 

* createTimeSlotsTest. void, no param.
> * Creates an Integer (testNumTimeSlots) that is equal to the return value of the createTimeslots() method. 
> * Calls the createTimeslots() method.
> * Asserts that the integer - testNumTimeSlots - is equal to 1 to successfully show createTimeslots() method. 

* getActiveStacksTest. void, no param.
> * Calls the getActiveStacks() method and makes its return value equal to a list of Strings (stackList).
> * Implements the MeetingControllerTestUtility.createScheduledMeetings() method to utilize a test datafactory. 
> * Asserts that the list of Strings (stackList) contains either 'Java', '.NET', or 'Salesforce'. 

* getEventsTest. void, no param.
> * Calls the getEvent() method and implements the test annotation (SeeAllData=True) in order to access database for testing the Api callout.
> * Implements the getEventMock class to create a mock Api callout to the Google Calendar Api. 
> * Asserts that the return value of the getEvent() method is equal to the getEventMock 'hangoutlink' -> the Google Meets Room URL. 