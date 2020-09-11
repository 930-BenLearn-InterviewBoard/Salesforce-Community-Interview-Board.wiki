_# **QuizSessionService**_

_This is an Apex class used for interacting with [Quiz Session](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Session__c) data._

## Used in

### Apex Classes:
> * [QuizAnswerService](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizAnswerService)
> * [QuizController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizController)
> * [QuizEditorController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizEditorController)
> * [QuizPostInstallScript](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizPostInstallScript)
> * [QuizSessionHelper](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizSessionHelper)
> * [QuizSessionTriggerHelper](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizAnswerTriggerHelper)

## Methods

* **getQuizSession:** Executes a SOQL query getting current session information
> * Returns Quiz_Session_c along with `Id`, `Phase`, and `Current Question` fields

* **getCurrentQuestion:** Executes a SOQL query getting session's current [Quiz Question](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Question__c)
> * Input: Id sessionId
> * Returns Quiz_Question_c

* **getSessionQuestions:** Executes a SOQL query getting provided session's questions
> * Input: Id sessionId
> * Returns List<Quiz_Question_c>

* **setSessionQuestions:** Deletes provided sessions current questions and replaces them with provided list of questions
> * Input: Id sessionId, List<Id> questionIds
> * Returns void
