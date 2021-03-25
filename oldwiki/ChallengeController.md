### ChallengeController

Used in:

> * displayChallenges

Methods:

* ChallengeName:

> * Input: RecordId of selected SubTech.
> * Output: list of ChallengeName.
> * Used for: This method is used to retrieve list of challenges based on SubTech Selected.

* ChallengeData:

> * Input: RecordId of selected SubTech and ChallengeName.
> * Output: Detail of Challenges.
> * Used for: This method is used to display the detail of Challenges based on SubTech selected

* Challengecompleted:

> * Input: ChallengeName.
> * Output: Returns message(Successfully updated, already Up-to date, completed successfully) based on the operation performed.
> * Used for: This method is used to send conformation of the operation that has performed. 

* Chalcomp:

> * Input: Challenge ID.
> * Output: Returns message(Successfully updated, already Up-to date, completed successfully) based on the operation performed.
> * Used for: This method is used to send conformation of the operation that has performed. 