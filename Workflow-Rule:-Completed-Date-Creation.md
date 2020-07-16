### Completed Date Creation

**Object**

Meeting (Meeting__c)

**Evaluation Criteria**

When a Meeting is created and everytime it's edited.

**Rule Criteria**

Meeting Status is changed from 'On Schedule' to 'Completed'

**Action**

> **Field Update**

> Completed Date Custom Field is updated to the current date flow was triggered. 

[Meeting__c.workflow-meta.xml](https://github.com/revaturelabs/Interview-Board-Frontend/blob/master/force-app/main/default/workflows/Meeting__c.workflow-meta.xml)

