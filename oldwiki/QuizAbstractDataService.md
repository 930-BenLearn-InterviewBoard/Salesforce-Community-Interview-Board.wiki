### QuizAbstractDataService

* Used in:
> * QuizAnswerService
> * QuizController
> * QuizPlayerService
> * QuizSessionService
> * QuizSettingService

Methods:
* getSingleRecord:
> * Input: String, List<sObject>
> * Output: sObject
> * User for: This method is used to return a single from the list<sObject>.

* NoRecordFoundException
> * Input: No arguments
> * Output: No return Value
> * Used for: Throwing an error when a record if not found.

* TooManyRecordFoundException
> * Input: No arguments
> * Output: No return Value
> * Used for: Throwing an error when to many records are contained into a list of sObjects.