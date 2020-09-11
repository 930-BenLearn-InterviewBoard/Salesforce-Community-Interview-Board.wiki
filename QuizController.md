### QuizController

* Used for:
> * _Currently no referenced_

Methods:
* getQuizSettings
> * Input: No Arguments
> * Output: QuizSettings
> * Used for: This method is used to setup the quiz client app connection to the quiz app on the org.

* getWinnerStats
> * Input: No Arguments
> * Output: QuizAnswerService.PlayerStats
> * Used for: This method is used to getting the winners for the current quiz session.

* getPlayerAnswerStats
> * Input: Id
> * Output: QuizAnswerService.PlayerStats
> * Used for: This method is used to get the players answers and stats with those answers.

* getCurrentQuestion
> * Input: Id
> * Output: QuizQuestion
> * Used for: This method is used to get the current quiz question.

* getAnswerStats
> * Input: No Values
> * Output: Map<String, Integer>
> * Used for: This method is used to get the stats of the question.

* getPlayerSortedByScore
> * Input: Integer
> * Output: List<QuizPlayer>
> * Used for: This method is used to get all players and sort them by the score they currently have.

* getPlayerSortedByAllTimeScore
> * Input: Integer
> * Output: List<QuizPlayer>
> * Used for: This method is used to get the all time score of the players.

* getQuizSession
> * Input: No arguments
> * Output: QuizSession
> * Used for: This method is used to get the current session.

* triggerNextPhase
> * Input: Id
> * Output: QuizSession
> * Used for: This method is used to return the quiz session of the current quiz phase.

* resetGame
> * Input: No argument
> * Output: No return value
> * Used for: This method is used to reset the current session, players in that session, and all scores.

* checkSettings
> * Input: No value
> * Output: No return value
> * Used for: This method is used to validate quiz app settings.