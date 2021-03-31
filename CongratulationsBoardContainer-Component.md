**CongratulationsBoardContainer**

* Controller: [CongratulationsBoardContoller](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/CongratulationsBoardController-Class)

* Nested Components:
> * AssociateSelection
> * CongratulationsBoard

* Actions:
> * refreshCongratsBoard : calls helper loadAssociateList, which calls getAssociateList from Apex controller. Sets the associateList attribute of the CongratulationsBoard component to the return value of the call, effectively refreshing it.

* Handlers:
> * name="addedAssociate" event="c:AddToCongratsBoard" action="{!c.refreshCongratsBoard}" : handles the AddToCongratsBoard custom COMPONENT event by calling the refreshCongratsBoard action.

For more information about the Congratulations Board, see [Congratulations Board (General)](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/Congratulations-Board-(General))