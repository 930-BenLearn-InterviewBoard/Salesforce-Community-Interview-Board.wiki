View:
* Displays question
* Submission form for user to submit question
* Submit button to submit a response
* List of responses from the same question

Attributes:
* Name = “Question” type=”String” - to grab and display a question
* Name = “body” type=”String”  - to save the response that a user can input
* Name  = “response” type=”Question_Response_c[]” - displays the list of responses to that specific question

Events and Actions:
* textChanged: This updates and saves the “body” attribute while the user inputs a response
* Init: This will display the question on the component while also calling the helper.getResponse to then display the list of responses for the same question
* createResponse: When the user clicks on the submit button this will then create our response record while updating the response list. If the user doesn’t have an input and presses the submit button, a toast will display saying that an input is needed. If there is input and the submit button is pressed, a toast will appear saying that the submission was successful and the response will be added to the list. 
