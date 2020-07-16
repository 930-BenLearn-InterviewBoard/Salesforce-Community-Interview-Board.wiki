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