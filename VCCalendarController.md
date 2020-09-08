# **VCCalendarController.apxc**

## **Aura Components:**

* VCCalendar.cmp

## **Methods:**


* ### **getTypePickListValues**
  * Returns a list of the stack types available for the user to choose.

  * Input parameters:
    * Nothing.

  * Returns: 
    * List<String> stackTypePicklist: A list of the available stack types.


* ### **getMeetings**
  * Gets the Id, Client Name, Start Time, and End Time of scheduled meetings.

  * Input Parameters:
    * Nothing.

  * Returns:
    * Map<String, meeting__c> meetingDetails: a map of the google event id paired with the specific meeting. 


* ### **getTimeSlots**
  * Converts start and end times associated with available time slots to a String for use in a picklist.
  
  * Input Parameters:
    * Nothing.

  * Returns:
    * List<String> timeSlots: A list of timeslots created. 


* ### **getFilteredTimeSlots**
  *  Filters time slots and converts format for use in picklist.

  * Input Parameters:
    * String Filter: Filter for the timeslots.


* ### **getNeedsApprovalTimeSlots**
  * Converts start and end times associated with time slots awaiting approval to a String for use in a picklist.

  * Input Parameters:
    * Nothing.

  * Returns:
    * List<String> timeSlots: a list of available approved timeslots.


* ### **setNeedsApprovalTimeSlots**
  * Change the meeting status for time slots not scheduled to awaiting approval.

  * Input Parameters:
    * String filter: Filter for the time slots.

  * Returns:
    * List<String> timeSlots: a list of available approved time slots.

* ### **getApprovalId**
  * Gets all meeting ids for meetings where their status is 'Awaiting Approval' that don't have a google_event_id yet and updates their name to 'Scheduled' when certain conditions are met.

  * Input Parameters:
    * String filter: Filter for the time slots.

  * Returns:
    * ID eventId: the id of an individual meeting record that has been updated to scheduled.

* ### **getId**
  * Gets all meeting ids for meetings that are already created in the Google Calendar.

  * Input Parameters:
    * String filter: Filter for the time slots.

  * Returns:
    * ID eventId: the id of an individual meeting record that has a Google event Id.

* ### **hasScheduledMeetings**
  * Counts the number of Meetings in the database that have a Google event Id (field is not null). 

  * Input Parameters:
    * None.

  * Returns:
    * Boolean True/False: Returns true if the count is greater than zero and false if it is not. 

* ### **hasUnScheduledMeetings**
  * Counts the number of Meetings in the database that do not have a Google event Id (field is null). 

  * Input Parameters:
    * None.

  * Returns:
    * Boolean True/False: Returns true if the count is greater than zero and false if it is not. 

* ### **getProfilePerm**
  * Determines whether the user has admin permissions to determine appropriate view.

  * Input Parameters:
    * Nothing.

  * Returns: 
    * Boolean AdminPerm: True or false for if they have administrator permissions or not. 
  


