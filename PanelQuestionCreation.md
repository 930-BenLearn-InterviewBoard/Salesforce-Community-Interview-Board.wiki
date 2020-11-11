Controller : “PanelQuestionCreation” (JS and Apex Class)
Helper: “PanelQuestionCreationHelper”

View:
* Question input
* Stack Selection (picklist)
> * Values: Salesforce, Java, .NET, Pop Culture
> * Description: Categorize question for quizzes and searches according to the subject (stack).

Attributes:
* Name= “DisplayList” type= “Boolean”
* Name= “question” type=  “String”
* Name= “questionStack” type= “String”
* Name= “questionType” type= “String”
* Name= “allStacks” type= “String[]” picklist values.
* Name= “availableTypes” type= “String[]” picklist values.
* Name=”typeMap” type= “Map” for stack type.
* Name= “isAssociate” type =Boolean (security implementation)

Events and Actions
* Function inputQuestion: Validation of inputs and call of helper (helper.saveQuestionHelper).
