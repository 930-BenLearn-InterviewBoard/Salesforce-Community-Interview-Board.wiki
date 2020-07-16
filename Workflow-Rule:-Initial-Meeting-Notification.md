### Initial Meeting Notification

Notifies associate 72 and 24 hours prior to a meeting

**Object**

Meeting Participant (Meeting_Participant__c) 

**Evaluation Criteria**

When a Meeting Participant  is created, and any time it's edited to subsequently meet criteria

**Rule Criteria**

When the Scheduled Date is in the future and the Meeting Participant is a Associate.
  
**Time Based Action**

> **Email Alert**

> 72 hours before the meeting, an Email Alert is sent to the associate.

> 24 hours before the meeting, an Email Alert is sent to the associate. 

[Meeting_Participant__c.workflow-meta.xml](https://github.com/revaturelabs/Interview-Board-Frontend/blob/master/force-app/main/default/workflows/Meeting_Participant__c.workflow-meta.xml)