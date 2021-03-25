Used in:
* ComparePanelAnswers Aura component
* ComparePanelAnswersTest.cls

Methods:
* textSimilarity()
> * 2 parameters:
> > * String mockInterviewResponse
> > * String bestCommunityAnswer
> * Get a similarity score between the two String parameters using the Twinword NLP API and returns it as a Decimal.
* getBestResponse()
> * 1 parameter:
> > * Id questionId
> * Gets the best voted answer from the database for the question specified and returns it as a String.
