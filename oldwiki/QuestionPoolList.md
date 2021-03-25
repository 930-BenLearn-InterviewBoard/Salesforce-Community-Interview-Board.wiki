Apex Controller : “QuestionPoolApexController”.
JS Controller: “QuestionPoolListController”.
JS Helper: “QuestionPoolListHelper”.

View:
* Panel Questions
> * Component type: datatable.
> * Description: displays a list of all the questions and their values from question database.
> * Checkbox for selecting rows.
> * ‘Delete Question’ button: it deletes selected questions.
> * ‘Lock/Unlock’ button: it locks selected questions.

* Responses 
> * Component type: datatable.
> * Description: displays a list of all the responses and their values associated with the questions selected in the ‘Interview Questions’ table.
> * Checkbox for selecting rows.
> * ‘Delete Response’ button: it deletes selected responses.

Attributes:
* Name ="question" type="object"
* Name="questionList" type="List”
* Name="response" type="Question_Response__c[]"
* Name="responseList" type="List"
* Name="selectedRowCount" type="integer" default ="0"
* Name="selectedQuestions" type="List"
* Name="selectedResponses" type="List"
* Name="empty" type="List"
* Name="emptyResponses" type="List"

Events and Actions: 
* doinit: Set up both tables, ‘Interview Question’ and ‘Responses’. Call get data function.
* Function getData: get questions from database.
* Function selectQuestion: get selected row ids from ‘Interview Questions’ table.
* Function selectResponse: get selected row ids from ‘Responses’ table.
* Function deleteButton: deletes selected questions.
* Function deleteResponse: deletes selected responses.
* Function lockResponse: lock selected questions preventing new responses to be associated with them.
