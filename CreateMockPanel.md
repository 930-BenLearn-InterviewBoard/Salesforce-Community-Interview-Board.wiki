## **CreateMockPanel**

### Controller: CreateMockInterviewController

### Attribute
> * List: LeftSideTypes : Contain List of Topics from selected Categories.
> * List: AllStacks : Contain List of Categories.
> * List: default : Contain List of Topics selected by user.
> * List: display : Contain List of Map that used to display Name, Selected Number, and Max Number.
> * Map: RightSideTypes : Contain Map of <String, Integer> where String is topic and Number is selected number.
> * Map: TypeMap : Contain Categories and all Topics under each Category.
> * String: ActiveStack : Contain the selected Category.
> * Boolean: viewState : Render or hide component.

### View:
> * Mock Panel setting for selecting topics and number of questions for each topic.

### Actions:
> * doInt: Initialize and load possible topics and selections for user to select.
> * changeView: Change boolean attribute based on event where True will render the component while false will keep it hidden.
> * handleFinishEvent: Reset user selections.
> * ChangeLeftSideType: Untouched from Mock Interview.
> * CreateMockPanelJS: Request for questions based on the select topics and number of questions and store it in Application Event UpdateMockPanelList.
> * holdRightSideTypes: Iterate through updated user input, leave the topics that remain the same or add the new topic to the list of topics and their number of question.
> * SelectAll: Add all topics in that category and iterate to add all new topics to the list of topics and their number of question.
> * DeselectAll: Removal all topics in that category and reset list of topics and their list of topics and their number of question.
> * setValue: Update the number of question for the selected topic. If the number of higher than the maximum number of questions for that topic, then it will change to the max. Any number lower than 1 will be set to 1. Otherwise it will be set to updated number.
---

## Overview

The CreateMockPanel component is used to display a list of category where each contains a list of topics. When you select a topic then a number for that topic is shown on the right. You can select how many question you want for that topic. Once selected, click button to generate Mock Panel test.

### Breakdown
> * CreateMockPanel.cmp
> * CreateMockPanelController.js
> * CreateMockPanelHelper.js

## Detailed Information

### CreateMockPanel.cmp
A clone of CreateMockInterview and modified to include an Integer list that correspond to the selected topics. The Integer list will allow user to input how many question they would like for that specific topic. Hidden background code will prevent users from inputting numbers higher than the max or lower than 1.

### CreateMockPanelController.js and CreateMockPanelHelper.js
These two JavaScript files are used to response to inputs and selections for each topic and send requests to the server. They will interact with the **CreateMockInterviewController** to get a list of randomized questions records or get the maximum number of questions available for the topics they selected.