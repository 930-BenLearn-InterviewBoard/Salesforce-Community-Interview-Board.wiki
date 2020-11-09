# MockPanelLauncher #

## Controller: CreateMockInterviewController ##

## View: ##
> * Mock Panel component that displays the questions grabbed from CreateMockPanel one at a time and allows the user to input a response that they can compare to the best answer 

## Actions: ##
> * retrievePanelQuestions: Method for retrieving the list of panel questions from the UpdateMockPanelList event and storing them in the component.
> * submitResponse: Saves text input into the response field on the Question__c object and presents buttons for next question.
> * nextQuestion: increments the value of the index attribute to go to the next question stored in the list.
> * finishButton: Button the to rest the panel and returns the view to the CreatMockPanel component.
> * handleFinishEvent: handles the finish event and returns view state to CreateMockPanel component.
> * fireCompareEvent: Fires the event for comparing the user input for response to the best response.
