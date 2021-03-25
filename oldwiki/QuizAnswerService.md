### QuizAnswerService

* Used in:
> * QuizAnswerRestResource
> * QuizAnswerTriggerhelper
> * QuizController
> * QuizPlayerStatsRestResource
> * QuizSessionHelper

Methods:
* getPlayerAnswerStats
> * Input: Id
> * Output: PlayerStats
> * Used for: This method is used to get the stats of the current users for the game session.

* getAnswerStats
> * Input: No arguments
> * Output: Map<String, Integer>
> * Used for: This method is used to get the answers for specific questions.

* create
> * Input: Id, String
> * Output: Quiz_Answer__c
> * Used for: This method is used to save the users answer for a quiz question.

* getUniquePlayerIds
> * Input: List<QuizAnswer__C>
> * Output: Set<Id>
> * Used for: This method is used to return only the Id's from a set of quiz answers.

* getPlayerQuestionMapping
> * Input: Set<Id>
> * Output: Map<Id, Id>
> * Used for: This method is used to map the question Id with the players Id.

* getCorrectAnswers
> * Input: Quiz_Question__c
> * Output: List<Quiz_Answer__c>
> * Used for: This method is used to get the correct answers ordered by oldest records first.

* getFromPlayer
> * Input: Id, Id
> * Output: Quiz_Answer__c
> * Used for: This method is used to get a single record for a single player.