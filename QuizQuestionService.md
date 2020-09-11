# **QuizQuestionService**

This is an Apex class used in the [QuizEditorController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizEditorController) Apex class for querying for a list of [Quiz Questions](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Question__c) based on `Stack` provided.

## Used in

### Apex Classes:
> * [QuizEditorController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizEditorController)

### Lightning Web Components:
> * [questionPicker](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/questionPicker)

## Methods

* **getQuestions:** Executes a SOQL query returning a list of questions based on the `Stack` provided by the [QuizEditorController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizEditorController) Apex class.
> * Input: String stack
> * Returns List<Quiz_Question_c>