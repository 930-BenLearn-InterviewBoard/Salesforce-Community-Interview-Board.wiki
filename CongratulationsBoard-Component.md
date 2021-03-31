## **CongratulationsBoard**

### Controller: [CongratulationsBoardController](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/CongratulationsBoardController-Class)

### View: 
> * dataTable for displaying every associate that has been selected within the last 7 days, along with the client that selected them and the date they were selected.

### Attributes:
> * name="associateList" type="list" : list of wrappers, each of which contain a row of information displayed in the dataTable.
> * name="columns" type="list" : defines the columns of the dataTable.

### Actions:
> * doInit : Populates the columns attribute. Calls helper loadAssociateList, which calls the getAssociateList method of the controller to populate the associateList attribute. 

### Nested Components:
> * showConfettiCMP
> * congratsText

For more information about the Congratulations Board, see [Congratulations Board (General)](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/Congratulations-Board-(General))


