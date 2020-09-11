# **QuizSessionHelper**

This is an Apex class that contains helper methods for logic related to [Quiz Sessions](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Session__c).


## Used in

### Apex Classes:
> * [QuizController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/QuizController)
> * [QuizSessionTriggerHelper]

## Methods

**computeScore:** Computes score awarded to use based on how fast they answer the question
> * Inputs: 
>    * Decimal curAnswerTimestamp
>    * Decimal minAnswerTimestamp
>    * Decimal minMaxTimestampDelta
> * Returns Long

<br/>  
<br/>  

**updatePlayerScores:** updates player answers and scores as well as refreshes ranks

<br/>  
<br/>  

**triggerNextPhase:** notifies session to move on to the next phase
> * Inputs: Id sessionId
> * Returns [Quiz_Session_c](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Session__c)

<br/>  
<br/>  

**getCurrentQuestionIndex:** gets the position of the current question from the list of questions in session
> * Inputs:
>   * [Quiz_Session_c](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Session__c) session
>   * List<[Quiz_Question_c](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Question__c)> questions

<br/>  
<br/>  

**pushPhaseUpdateToPlayerApp:** moves the player app to the provided `Phase`
> * Inputs: String phase

<br/>

## Custom Exceptions

**QuizPhasePushException:** thrown in the `pushPhaseUpdateToPlayerApp` method when an invalid `Phase` is passed in

<br/>

**InvalidPhaseException:** thrown in the `triggerNextPhase` method when an unsupported quiz `Phase` is reached