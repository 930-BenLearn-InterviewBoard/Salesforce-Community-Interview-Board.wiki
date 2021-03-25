**CreateMeeting**

* Controller: CreateMeetingApexCont

* View:
> * Form to create a meeting:
> > * Input Meeting fields
> > * Select Interviewer picklist
> > * Select batch picklist
> > * Optional: Associates picklist
> > * Button: clickcreate

* Attributes:
> * name=""meeting"" type=""Meeting__c"" default=""{'sObject':'Meeting__c', 'Name':''}""
> * name=""allbatch"" type=""Boolean""
> * name=""associates"" type=""Contact[]"" default=""[]""
> * name=""batchAssociates"" type=""Contact[]"" default=""[]""
> * name=""interviewers"" type=""Contact[]""
> * name=""ascbatchmap"" type=""Map"" default=""{}""
> * name=""batches"" type=""Account[]""
> * name=""selInterviewer"" type=""Id""
> * name=""selAssociate"" type=""Id""
> * name=""buttonLabel"" type=""String"" default=""Create Meeting""
> * name=""buttonStatus"" type=""Boolean"" default=""false"""

* Events and Actions:
> * init: Call getAll method of controller class
> * "registerEvent :""throwMeeting"" : **fire() is commented out**
> * clickcreate: call createMeetingAllBatch or createMeeting methods of controller. And reset form.



