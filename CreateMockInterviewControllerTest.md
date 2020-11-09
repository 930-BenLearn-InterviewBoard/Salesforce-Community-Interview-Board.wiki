**CreateMockInterviewControllerTest.**

Test class for CreateMockInterviewController. 

Methods:
* getTypePicklistValuesTest. Void, no param. 
> * Checks return vs the stack and type dependencies found in the org.

* makeQuestions. Void, no param. 
> * Test setup so that the following methods have a question pool from which to test.
> * Creates an Associate so the following methods can be run as a specified user.

* createMockInterviewPositiveTest. Void, no param. 
> * Tests that when createMockInterview is given expected values it creates a mock interview with the proper number of questions.

* createMockInterviewNegativeTest. Void, no param. 
> * Tests that when createMockInterview is given null values in place of an integer it creates a mock interview with the no questions.

* createMockPanelPositiveTest. Void, no param.
> * Tests that when CreateMockPanel is given expected values then it will return a List of Integer with maximum number of questions for each value.

* createMockPanelNegativeTest. Void, no param.
> * Tests that when CreateMockPanel is given values that does not exist then it will return a List of Integer with 0s.

* createMockPanelNullTest. Void, no param.
> * Tests that when CreateMockPanel is given null value then it will return an empty Integer List.