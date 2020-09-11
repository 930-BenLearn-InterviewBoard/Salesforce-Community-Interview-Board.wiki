**AssociateWrapper**

* Controller: [AssignStacksPageController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/AssignStacksPageController)


* View:
> * Input Search (associates and stacks) + select buttons
> * Datatables to display associates and stacks
> * Currently Selected Associate and Stack Confirmation boxes
> * Button to Assign the selected stack to selected user 
> * Confirmation message, nothing shown until attempted assignment

* Attributes:
> * name="SKey" type="String" Search Key for Associate
> * name="SStaKey" type="String" Search Key for Stack
> * name="AssoKey" type="String" Currently Selected Associate ID
> * name="StaKey" type="String" Currently Selected Stack ID
> * name="Associate" type="contact[]" Currently Shown Associates
> * name="Stacks" type="contact[]" Currently Shown Stacks
> * name="columns" type="List" Set up for columns of Associate table
> * name="stackColumns" type="List" Set up for columns of Stack table
> * name="Notification" type="String" Message to show a Stack has been assigned

* Events:
> * registerEvent :""AssociateName"":  handleRowAction : Set Id of the selected row for the Event
> * init: Set colums for data tables