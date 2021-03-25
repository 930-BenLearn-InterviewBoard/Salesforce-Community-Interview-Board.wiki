**MeetingAssignment**

* Controller: MeetingAssignmentController

* View:
> * Child: CreateMeeting
> * Picklist with available batches
> * Picklist with associates
> * Button to search

* Attributes:
> * name="assocName" type="String" 
> * name="batchName" type="String"
> * name="assocList" type="String[]" 
> * name="batchSelect" type="String[]"

* Events and Actions:
> * init: Calls getBatchNames to populate first picklist
> * initAssocs:sets a list in associate dropdown based on batch entry, triggered when batch is set parameters. Calls getAssociates
> * handleClick: Click Button: Gets the selected batch and the selected associate  and calls getMeetings method of the controller
