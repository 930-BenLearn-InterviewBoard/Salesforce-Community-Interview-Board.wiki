Used In:
* Aura Component:
> * ResponseComponent

Methods:
* getQuestion: Fetches input question
> * Input: String questionId
> * Returns: Question Object
* addResonse: Finds the Id of the question and creates a response with a lookup to that Id
> * Input: String of response, String of question
> * Will find the Id of the question based matching the string input and the body of a question
> * Will use the Id to find the matching Record for the Question lookup field
> * Will add the response to the the Body field
> * Inserts response
* getResponse: Returns all responses of a question from the Id after finding the Id based on the input
> * Input: String of question
> * Will first find the Id of the question by matching the string input with the body field of all questions
> * Will use the Id to find all response records that have the same question in the lookup field.
> * Returns: List<Question_Response__c>
* rateResponse: Creates a rating for a response
> * Input: String name, Integer rating
> * Will find the response based on the matching string input
> * Creates a rating object associated to the response object.
* getUserVotes: Finds ratings for associated response.
> * Returns: List<Question_Response_Rating__c>