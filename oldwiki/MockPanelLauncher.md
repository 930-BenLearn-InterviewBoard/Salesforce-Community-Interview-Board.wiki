# MockPanelLauncher #

### Controller: CreateMockInterviewController 

## Overview: 
The Mock Panel Launcher component displays the panel questions grabbed from the CreateMockPanel component and displays them one at a time so the user can input a response to practice answsering a Panel question. They then have the option of comparing the answer they wrote to the community best response.

### Attributes 
> * name="QuestionList" type="List" - Holds the list of panel questions to be asked.
> * name="QListIndex" type="Integer" default="0" - Represents the current question number.
> * name="QuestionId" type="Id" - Id of the current question.
> * name="QuestionText" type="String" - Text body of the current question being displayed.
> * name="ResponseBody" type="String" - Holds the user inputted response to the current question.
> * name="ResponseComparison" type="Boolean" - shows response comparison component when true.
> * name="viewState" type="Boolean" default="true" - Hides the Mock Panel Launcher component when true, changes to false when "Create Mock Panel" button is clicked in CreateMockPanel component.
> * name="submitted" type="Boolean" default="false" - Turns to true when submit button is clicked.
> * name="finalQuestion" type="Boolean" default="false" - Turns to true if user is on final question of the list.

### Events: 
> * registerEvent name="finishPanel" type="c:finishPanelEvent" - Application event that notifies the other components that the panel is done and finish button has been clicked.
> * registerEvent name="CompareEvent" type="c:CompareAppEvent" - Application event that sends current question text to ComparePanelAnswers component.

### Handlers: 
> * handler event="c:UpdateMockPanelList" action="{!c.retrievePanelQuestions}" - Receives list of panel questions from CreateMockPanel component.
> * handler event="c:finishPanelEvent" action="{!c.handleFinishEvent}" - Resets component attributes and sets viewState to true, hiding the MockPanelLauncher component.

## Breakdown: 
> * MockPanelLauncher.cmp
> * MockPanelLauncherController.js
> * MockPanelLauncherHelper.js

### Controller Methods: 
> * retrievePanelQuestions: Method for retrieving the list of panel questions from the UpdateMockPanelList event and storing them in the component.
> * submitResponse: Saves text input into the response field on the Question__c object and presents buttons for next question.
> * nextQuestion: increments the value of the index attribute to go to the next question stored in the list.
> * finishButton: Button the to rest the panel and returns the view to the CreatMockPanel component.
> * handleFinishEvent: handles the finish event and returns view state to CreateMockPanel component.

### Helper Methods: 
> * loadQuestion: Displays the current question text in the component based on the QListIndex, stores its question id in the QuestionId attribute, and resets the ResponseBody.