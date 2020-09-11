# **QuizEditorController**

This is an Apex class used for querying for a list of [Quiz Questions](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Question__c) and saving questions that the User selects in the LWC to the [Quiz Session](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Session__c).

## Used in

### Lightning Web Components:
> * [questionPicker](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/questionPicker)

## Methods

* **getAllQuestions:** Calls out to the `getQuestions` method in the [QuizQuestionService](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizQuestionService) Apex class, providing it with a `Stack` choice made by the User in the LWC.
> * Input: String stack
> * Returns List<QuizQuestions>

* **setSessionQuestions:** Calls out to the `setSessionQuestions` method in the [QuizSessionService](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizSessionService) Apex class, providing it with session Id as well as a list of question Ids.
> * Inputs: ID sessionId, List<Id> questionIds
> * Returns void

* **getSessionQuestionIds:** Calls out to the `getSessionQuestions` method in the [QuizSessionService](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizSessionService) Apex class, providing it with session Id.
> * Inputs: ID sessionId
> * Returns List<Id> questionIds