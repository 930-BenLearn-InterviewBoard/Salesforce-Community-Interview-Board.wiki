**AssociateWrapper**

* Controller: [AssociateController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/AssociateController)

* View:
> * Input Search associates + button
> * Datatable display associates
> * Child: [AssociateInfo](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/AssociateInfo)
> * Child: [CompletedInterviews](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/CompletedInterviews)
> * Child: [AssociateMeetings](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/AssociateMeetings)

* Attributes:
> * "name=""SKey"" type=""String"" Search Key
> * name=""Associate"" type=""contact[]""
> * name=""columns"" type=""List""

* Events:
> * "registerEvent :""AssociateName"":  handleRowAction : Set Id of the selected row for the Event
> * init: Set colums for data table




