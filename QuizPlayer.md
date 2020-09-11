**QuizPlayer.**

Used in:

* Converting a quiz player object into the QuizPlayer Class which can be used in Aura components. 

Methods:

* QuizPlayer(): An empty Constructor method that assigns no variables.
> * Input: None
> * No return type

* QuizPlayer(Quiz_Player__c player): A Constructor Method that uses a Quiz_Player__c record to assign ID, name, score, and rank a player has.
> * Input: Quiz_Player__c object
> * No return type

* QuizPlayer(User player, boolean x): A Constructor that uses a User record to assign the ID, name, and totalQuizPoints a player has.
> * Input: User player to get the Id, name and totalQuizPoints. Boolean x to allow it to associated with a boolean value.
> * No return type

* fromRecordListAllTime:  Goes through a list of User Records to create QuizPlayer objects with a total all time score.
> * Input: A list of user records to query through to make QuizPlayer objects.
> * Return: The list of QuizPlayer objects created in the method.

* fromRecordList:  Goes through a list of Quiz_Player__c Records to create QuizPlayer objects.
> * Input: A list of Quiz_Player__c Objects passed in.
> * Return: The list of QuizPlayer objects created in the method.