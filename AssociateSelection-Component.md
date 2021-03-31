**AssociateSelection**

* Controller: [AssociateSelectionContoller](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/AssociateSelectionController-Class)

* View: 
> * Picklist of associates to select from.
> * Picklist of clients to select from.
> * "Add Associate" button to add the associate to the Congratulations Board.

* Attributes:
> * name="associateList" type="list" : list that stores the Associates displayed in the associate picklist.
> * name="clientList" type="list" : list that stores the Clients displayed in the client picklist.
> * name="selectedAssociate" type="Id" : holds the id of the associate selected from the associate picklist.
> * name="selectedClient" type="Id" : holds the id of the client selected from the client picklist.

* Actions:
> * doInit : calls helper loadPicklists, which calls getPicklistLists from the Apex controller. The return value is used to populate the associateList and clientList attributes.
> * updateSelectedAssociate : triggered when the associate picklist's value changes. Sets the selectedAssociate attribute to the newly selected value.
> * updateSelectedClient : triggered when the client picklist's value changes. Sets the selectedClient attribute to the newly selected value.
> * addAssociate : triggered when "Add Associate" button is clicked. Calls helper linkAssociateToClient, which calls linkAssociateToClient from the Apex controller. Fires the force:showToast event to notify the user if the call succeeds or runs into any errors. Resets all attributes. If the call is successful, the addedAssociate event is also fired. 

* Events:
> * force:showToast (Standard Event)
> * addedAssociate : COMPONENT event intended to work with CongratulationsBoardContainer component to refresh the CongratulationsBoard component after an associate is added to the Board.

For more information about the Congratulations Board, see [Congratulations Board (General)](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/Congratulations-Board-(General))