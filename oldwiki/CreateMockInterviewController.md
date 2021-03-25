**CreateMockInterviewController.**


Used in:
* Aura Components:
* > CreateMockInterview.

Methods:
* getQuestionList: returns a randomized list of questions that is evenly distributed amongst a list of specified types.
> * Input: Integer, corresponding to the number of questions desired, and List<String>, corresponding to the types of questions desired.
> * Returns List<Question__c> randomly pulled from all the available questions.

* createMockInterview: creates a new mock interview for the user who calls it
> * Input: Integer, corresponding to the number of questions desired, and List<String>, corresponding to the types of questions desired.
> * Void Return.

*getTypePicklistValues: Returns a map where stacks are the key and the corresponding list of types as the value in the key-value pairing.
> * Input: This method takes in no input.
> * Returns Map<String, List<String>> where the first string is a stack and the list of strings is the corresponding types as outlined via the field dependencies.

*getNumQuestionListByTopic: Returns a randomized list of questions distributed based on the selected topics and the number of questions selected for each.
> * Input: List<Map<String, Object>>, List of Maps. Each Map contains name and number string corresponding to the topic name and number of questions.
> * Returns List<Question__c> randomly pulled from selected topic and number of questions per topic.

*getNumberOfQuestionType: Returns a list containing the max number of questions available for select topics.
> * Input: List<String>, where each string in the list is a topic
> * Returns List<Integer> where each Integer is the max number of questions for each topic.