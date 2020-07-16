### Client Interview Notification

Notify the client of upcoming interview within 3/1 days

**Object**

Meeting Participant (Meeting_Participant__c) 

**Evaluation Criteria**

When a Meeting Participant  is created, and any time it's edited to subsequently meet criteria

**Rule Criteria**

When the Scheduled Date is in the future and the Meeting Participant is a Client.
  
**Time Based Action**

> **Email Alert**

> 24 hours before the meeting, an Email Alert is sent to the client.

> 3 hours before the meeting, an Email Alert is sent to the client. 

[Meeting_Participant__c.workflow-meta.xml](https://github.com/revaturelabs/Interview-Board-Frontend/blob/master/force-app/main/default/workflows/Meeting_Participant__c.workflow-meta.xml)