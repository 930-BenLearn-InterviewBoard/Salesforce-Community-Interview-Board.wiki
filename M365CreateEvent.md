# M365CreateEvent Class

## Class Purpose
This class was for testing out Microsoft Graph callouts for the M365 transition. It is not being used by the project.

## Attributes
No public attributes.

## Methods
### public static String requestAccessToken()
This method calls the /oauth endpoint and returns an access token. The access token needs to be added to the request header for calls to some Microsoft Graph endpoints. 

Returns:
  - String

### public static void createNewEvent()
This method creates a dummy event, and was used to test out the /calendar endpoint using a POST request. This method calls the requestAccessToken() method above and use the returned access token in the request header for this API callout. We were unable to work out the 'MailboxNotEnabledForRESTAPI' error message that was returned from the callout.

Returns:
  - Nothing

### public static Object getOutlookContacts(String searchKeyword)
This method returns contacts from the accounts related to the Azure Portal. This method calls the requestAccessToken() method above and use the returned access token in the request header for this API callout. We were unable to work out the 'MailboxNotEnabledForRESTAPI' error message that was returned from the callout.

Input parameters:
  - A search string

Returns: 
  - An object containing matching contacts based on the searchKeyword input

## public static Object getCalendarEvents()
This method returns calendar events based on a hard-coded 'User Principal Name' (which can be found in the Azure Portal). This method calls the requestAccessToken() method above and use the returned access token in the request header for this API callout. We were unable to work out the 'MailboxNotEnabledForRESTAPI' error message that was returned from the callout.
Returns: 
  - An object containing calendar events for the User identified by their 'User Principal Name'.
  