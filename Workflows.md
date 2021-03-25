There are 6 workflows in the org, however all of them except one is inactive.

In fact, the **Client interview notification** and the **Initial Meeting Notification** Workflows both have reference to an ID that will be different in your copy of the org, so they only ever worked in a single org. These need to be fixed, ignored or deleted.

The only active workflow is the MeetingCompleted workflow:

## MeetingCompleted Workflow:

IF the **Meeting__c** object is updated to be COMPLETE
AND the meeting file does not have a finished time (aka **Completed__c** equals NULL)
Then, set the completed time to **right now** (TODAY())