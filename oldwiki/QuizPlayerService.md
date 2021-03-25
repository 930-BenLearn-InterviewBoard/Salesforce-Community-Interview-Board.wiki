### QuizPlayerService

* Used in:
> * QuizAnswerService
> * QuizController
> * QuizPlayerService
> * QuizSessionHelper
> * QuizSessionTriggerHelper

Method:
* getFromId
> * Input: Id
> * Output: Quiz_Player__c
> * Used for: This method is used to return a single record by the Id.

* getFromName
> * Input: String
> * Output: Quiz_Player__c
> * Used for: This method is used to return a single record.

* getPlayersSortedByScore
> * Input: Integer
> * Output: Quiz_Player__c
> * Used for: This method is used to get the score for the currently active quiz.

* getPlayersSortedByAllTimeScore
> * Input: Integer
> * Output: Quiz_Player__c
> * Used for: This method is used to get the score for the all time best game.

* getPlayers
> * Input: No arguments
> * Output: Map<Id, Quiz_Player__c>
> * Used for: This method is used to get all the players in the current quiz session.

* deleteAnswersAndPlayers
> * Input: No arguments
> * Output: No return values
> * Used for: This method is used to remove all answers and users from the quiz.

* updateUserScore
> * Input: No arguments
> * Output: No return values
> * Used for: This method is used to updated the overall user score.

* assignRanking
> * Input: No arguments
> * Output: No return values
> * User for: This method is used to assign a ranking to the user with the best scores.