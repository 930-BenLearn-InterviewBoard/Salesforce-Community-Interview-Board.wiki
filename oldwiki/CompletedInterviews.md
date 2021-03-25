**CompletedInterviews**

* Controller: [completedInterviewController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/completedInterviewController)

* View: 
> * DataTable with meetings info

Attributes:
> * "name=""meetings"" type=""Meeting__c[]""
> * name=""columns"" type=""List"""

* Events and Actions:
> * init: Set the columns of the table
> * AssociateName: action="{!c.handleEvent}: Get the param passed in the event and call getMeetings of controller class




