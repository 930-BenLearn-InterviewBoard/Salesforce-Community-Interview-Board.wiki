Used in:
* Aura component:
> * QuestionPoolList.cmp

Methods:
* getQuestionPool
> * No parameters
> * Return: List<Question__c>
> * Fetches all the questions from database.
* deleteQuestions 
> * Inputs: Array of questions Ids - Id[].
> * Return: Void.
> * Querys the database for questions selected by the user by Id and deletes them.
* getResponses
> * Input: list<id> questionId
> * Return: list<Question_Response__c>
> * Fetches all responses associated with the questions in the list passed as the parameter.
* deleteResponses
> * Inputs: Array of Responses Ids - Id[].
> * Return: Void.
> * Queries the database for responses selected by the user by Id and deletes them.
*lockQuestions
> * Inputs: Array of questions Ids - Id[].
> * Return: Void.
> * Queries the database for selected questions where provided the Id and changes the locked field to be either true or false.
