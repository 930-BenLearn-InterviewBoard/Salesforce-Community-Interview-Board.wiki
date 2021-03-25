# **questionPicker**

This is a Lightning Web Component used on the [Quiz Session](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Session__c) object record detail page to filter and select [Quiz Questions](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Question__c) to provide to the session.

**This component utilizes the [QuizEditorController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizEditorController) Apex class.**

## JavaScript Controller Methods

**getObjectData:** gets the object data for [Quiz Question](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Question__c) in order to store the default record type in a variable for later use
> * Input: 
>   * getObjectInfo- imported from `lightning/uiObjectInfoApi`, this gets object information based on a provided objectApiName
>   * objectApiName - the Api name for the [Quiz Question] object  
  
<br/>  
<br/>  
  
**wiredPickListValue:** gets the picklist values for the `Stack` field to populate `combobox` in LWC allowing Users to make a selection
> * Input: 
>   * getPicklistValues- imported from `lightning/uiObjectInfoApi`, this gets picklist values based on recordTypeId and fieldApiName
>   * recordTypeId - value for the record type id, the variable provided is obtained in the `getObjectData` method
>   * fieldApiName - the Api name for the `Stack` field

<br/>  
<br/>  

**getAllQuestions:** gets all [Quiz Questions](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Question__c) corresponding to the user's choice of `Stack` picklist
> * Input: 
>   * getAllQuestions- imported from [QuizEditorController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizEditorController) for querying for quiz questions
>   * stack - User's choice of `Stack`

<br/>  
<br/>  

**getSessionQuestionIds:** gets all [Quiz Questions](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Question__c) Ids from provided session Id
> * Input: 
>   * getSessionQuestionIds- imported from [QuizEditorController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizEditorController)
>   * sessionId - the session to pull the question ids from

<br/>  
<br/>  

**handleQuestionChange:** handles moving questions from `Available` to `Selected` in HTML `dual-listbox` element
> * Input: 
>   * event

<br/>  
<br/>  

**handleSaveClick:** handles when the user saves `Selected` questions to the session

<br/>  
<br/>  

**handleRandomizeClick:** handles when the user clicks the `Randomize` button

<br/>  
<br/>  

**handleChange:** handles when the user makes a change to their selected `Stack` in the `combobox`
> * Input: 
>   * event

<br/>  
<br/>  

**showToast:** notification library that alerts the user of successes and errors
> * Input: 
>   * title - notification title
>   * message - notification message
>   * variant - type of notification, ie, success or error

<br/>  
<br/>  

**get isLoading:** returns whether or not the component is currently loading

<br/>  
<br/>  

**get cardTitle:** dynamically changes the title to notify the user if there are unsaved changes

<br/>  
<br/>  

**get selectedLabel:** dynamically changes the `Selected` label of the `dual-listbox` to include the number of questions selected


