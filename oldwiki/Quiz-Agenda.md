# **Quiz Agenda**
## Sources: 
1. https://trailhead.salesforce.com/content/learn/projects/build-your-first-app-with-lightning-web-components-open-source
2. https://trailhead.salesforce.com/content/learn/projects/convert-lightning-web-components-open-source-to-salesforce/

This is the start of a Lightning web component that can be used in a Lightning App page or a Lightning Home page. The component could be developed into a single page application for managing quizzes. Currently, the component displays a list of quizzes based on [phase](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/blob/2007-QA-Danielle/package/objects/Quiz_Session__c/fields/Phase__c.field-meta.xml), [date](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/blob/2007-QA-Danielle/package/objects/Quiz_Session__c/fields/Date_and_Time__c.field-meta.xml), and [stack- when at least one question is associated to the quiz](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/blob/2007-QA-Danielle/package/objects/Quiz_Session__c/fields/Current_Question__c.field-meta.xml). 

**Because the solution requires a SOQL query that fetches records and related records, this component utilizes an apex class named [SessionController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/SessionController) which is called in the [sessionList](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/blob/2007-QA-Danielle/package/lwc/sessionList/sessionList.js) JavaScript class.**

## Component Definition

**firstApp.html:** Host component markup for the sessionList component. 
> * Base Lightning component: 
>   * lightning card
> * template if:true: 
>   * conditionally renders sessionList component (useful for navigation when a user clicks a specific session)
  
<br/>  
<br/>  
  
**firstApp.js:** Setup for navigation events
> * Properties: 
>   * sessionId - recordId for specific session loaded in list
>   * state - String value for state of the application used in getters to switch between application states
> * Functions:
>   * handleNavigate - Not currently in use. Handles navigation between list of all sessions and the view of a specific session
         Input: event
>   * isStateList - used in firstApp.html to set the state of the application to list
>   * isStateDetails - should be used in firstApp.html to render a sessionDetails component


<br/>  
<br/>  

**firstApp.js-meta.xml:**  

> * "masterLabel" set to Quiz Agenda  : Names component for use in Lightning Builder 
> * "isExposed" set to true: Declares visibility of component for use in Lightning Builder

  
<br/>  
<br/>  


**sessionList.html:** Mark up for component nested in body of firstApp.html
> * Input: Search bar 
>   * handleSearchKeyInput: function defined in sessionList.js
> * template for:each 
>   * {sessions} - array declared in sessionList.js and populated based on return of SOQL query from [SessionController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/SessionController)
> * nested for:item "session"
>   * accessor to item in the array
> * Base Lightning Component
>     * lightning button: click functions needed but specific logic will depend on implementation. 



<br/>  
<br/>  

**sessionList.js:** imports Salesforce data with call to exposed Apex method and handles user clicks
> * Properties: 
>   * sessions - array to hold data returned from Apex method
>   * searchKey - String to hold data returned from user input
> * Functions:
>   * @wire - $search key connects user search input with SOQL query from Apex
>   * handleSearchKeyInput - assigns user input to searchkey property 
>   * handleSessionClick - should be used to handle navigation
>   * handleClick - variations of this should be used to handle buttons in different scenarios. So, handleClickCancel, handleClickClone, handleClickReschedule, and handleClickLaunch.

<br/>  
<br/>  




## Needs for Next Iteration: Navigation & Buttons 
**Navigation**
> * Navigate to specific session with edit access (Administrator or Associate with Administrator permission set)
> * Navigate to specific session without edit access (Associate)

**Buttons**
> * Render conditionally (If date/time field is before now, render list with clone button and no other button)
> * Render multiple templates