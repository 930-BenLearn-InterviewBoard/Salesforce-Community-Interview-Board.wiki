# **GoogleCallout.apxc**

Does not get used, but is a good reference for understanding how the callouts work.

## **Methods:**

* ### **createEvent**
  * The method creates the event in Google and updates the same event in Salesforce.

  * Input Parameters:
    * String meetID: The Id for the particular meeting.
    * String sum: The name of the meeting.
    * DateTime startDate: The start date and time of the meeting.
    * DateTime endDate: The end date and time of the meeting.

  * Returns:
    * Nothing. 


* ### **getEvent**
  * The method that grabs a meeting based on the Google_Event_Id on an event created earlier and returns the meeting link.

  * Input parameters:
    * Nothing. 
  
  * Returns:
    * String eMeet: A string containing the google meets link. This is used to go to the meet itself.
 

* ### **updateEvent**
  * This method will update a given event based on the given event ID or Google_Event_Id.

  * Input Parameters:
    * String editEID: The Google_Event_Id to be used as a reference.
    * String editSum: The Name of the event being edited.
    * DateTime editStartDate: The start date and time to be edited. 
    * DateTime editEndDate: The end date and time to be edited. 

  * Returns:
    * Nothing.