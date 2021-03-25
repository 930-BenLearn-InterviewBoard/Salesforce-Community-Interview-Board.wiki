**MockInterviewQuestionPool**

* Child component of MockInterviewPrepareWithFlowLaunch.
* Attributes:
> * name="parentid" type="string"
> * name="question" type="object"
> * name="questionList" type="List"
> * name="selectedRowCount" type="integer" default ="0"
> * name="selectedQuestions" type="List"
* Table component to display list of question linked to an interview.
* Event init: doInit action. Calls getQuestionPool apex method.
* Delete button to delete selected questions. Onclick: deleteButton calls Apex method deleteQuestions.
* Event force:refreshView, action isRefreshed. Show the updated list of questions automatically after a deletion.
