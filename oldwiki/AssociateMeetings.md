**AssociateMeetings**

* Controller: [AssociateMeetingsController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/AssociateMeetingController)

* View: DataTable with meetings info.

* Attribute: 
> * name="meetings" type="Meeting__c"
> * name="columns" type="List"

* Events
> * init: Set the columns of the table
> * Handle: AssociateName: Get the param passed in the event and call getMeetings of controller class


