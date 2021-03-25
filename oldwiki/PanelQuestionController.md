Used in:
* Aura component:
> * PanelQuestionCreation

Methods:
* saveQuestion
> * Input: String subject, String question, String meeting.
> * Return: Void.
> * Insert questions in the panel's question database. 
* getTypePicklistValues  
> * No parameters
> * Return: Map<String, List<Strings>>
> * Get the type picklist sorted by stack.
* isAssociate
> * No parameters
> * Return: Boolean
> * Get the user info for enforcing security  (not used for question creation, but it is referenced in the saving question process and should be kept for future security implementations.) 
