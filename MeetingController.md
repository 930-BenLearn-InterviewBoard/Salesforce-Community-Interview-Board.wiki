# **MeetingController.apxc**

## **Aura Components:**


  * MettingCmp.cmp

## **Methods:**



* ### **getProfilePerm**
  * Gets the profile permissions of the user. 

  * Input parameters:
    * Nothing. 

  * Returns:
    * Boolean AdminPerm: Checks whether or not a user has the Admin Permissions. 


* ### **createEvent**
  * The method creates the event in Google and updates the same event in Salesforce.

  * Input Parameters:
    * String meetID: The Id for the particular meeting.
    * String sum: The name of the meeting.
    * DateTime startDate: The start date and time of the meeting.
    * DateTime endDate: The end date and time of the meeting.

  * Returns:
    * Nothing. 


* ### **createTimeSlots:**
  * Creates the timeslots that an interviewee can then select. It will break up the given time that the interview selects out into hour chunks. 

  * Input Parameters:
    * DateTime startTime: The start date and time of the time chunk.
    * DateTime endTime: The end date and time of the time chunk.
    * String tStack: The learning stack that the interview can select for the timeslots. This determines the content of the interview.

  * Returns: 
    * Integer numTimeslot: The number of timeslots that were created. 


* ### **getActiveStacks:**
  * Gets and returns the active stacks that an interviewer or interviewee can select to interview on.

  * Input Parameters:
    * Nothing.

  * Returns:
    * List<String> activeStacks: The list of all active stacks in the org/meeting.

* ### **getEvent**
  * The method returns the Google Meets hangout link of a Meeting__c record by querying for the Google_Event_Id__c field based off its meeting id.

  * Input Parameters:
    * String meetingId: The Id for the particular meeting.

  * Returns:
    * meetLink: A string variable that converts the 'hangoutLink' of the Google Calendar Api into a useable string.