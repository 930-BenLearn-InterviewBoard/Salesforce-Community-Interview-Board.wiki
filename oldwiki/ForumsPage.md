Component:
* Apex Controller:
> * ForumsPageApexController
* Attributes:
> * activeSections
> > * A list of active sections used in the lightning accordion
> * showQuestionsList
> > * Boolean used in an aura:if to display the list of questions
> * showQuestion
> > * Boolean used in an aura:if to display the response component
> * recentCategory
> > * Keeps track of the most recent category selected, this is used when displaying the related questions.
> * recentSubTech
> > * Keeps track of the most recent sub tech selected, this is used when displaying the related questions.
> * questionsList
> > * This is used to store the list of questions retrieved from the controller, that is then iterated through when displayed.
> * relatedQuestionsList
> > * This is used to store the list of related questions retrieved from the controller, that is then iterated through when displayed.
* Left Side:
> * This section of the component displays all of the categories in a <lightning:accordion> along with their sub techs listed using slds-nav-vertical styling.
* Middle:
> * This section of the component displays all of the available questions, after choosing a sub tech, by iterating through the questionsList attribute, making them into clickable buttons to take you to that question.
After selecting a question, this section of the component displays the selected question by calling the response component into play.
* Right Side:
> * This section of the component displays all of the related questions by iterating through the relatedQuestionsList attribute, making them into clickable buttons to take you to that question.

Controller:
* Methods:
> * saleforceClicked:
> > * This function runs whenever a Salesforce sub category is clicked.
> > * It sets the most recent category attribute used when displaying the related questions.
> > * Switches based on which subcategory was selected and runs a SOQL query passing in the main category, and sub category.
> * javaClicked:
> > * This function runs whenever a Java sub category is clicked.
> > * It sets the most recent category attribute used when displaying the related questions.
> > * Switches based on which subcategory was selected and runs a SOQL query passing in the main category, and sub category.
> * netClicked:
> > * This function runs whenever a .NET sub category is clicked.
> > * It sets the most recent category attribute used when displaying the related questions.
> > * Switches based on which subcategory was selected and runs a SOQL query passing in the main category, and sub category.
> * popCultureClicked:
> > * This function runs whenever a pop culture sub category is clicked.
> > * It sets the most recent category attribute used when displaying the related questions.
> > * Switches based on which subcategory was selected and runs a SOQL query passing in the main category, and sub category.
> * grabQuestions:
> > * This function runs whenever a question is selected.
> > * Switches the boolean values of the attributes to display the response component properly.
> > * Fires the ResponseQuestionEvent to pass the ID of the question to the response component so it can display the appropriate question.
> > * Runs the getRelatedQuestions server-side controller method to populate the related questions list with all of the questions of that category, and subcategory except for the currently selected question.
