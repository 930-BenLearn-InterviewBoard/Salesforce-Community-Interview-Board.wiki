### Link User to Players

* Triggered By:
> * Associate Player with User - Process



* Flow Elements:
> * Get User (Get Record)
> * User Found? (Decision)
> * Link User to Player (Update Records)



* Get User:
> * Queries all user records for a matching username
> * Stores ID, Name and Username fields from the matching user record

* User Found? : 
> * Determines if a matching user record is found or not

* Link User to Player: 
> * If a matching record is found then this element of the flow will replace the player provided name with the matching user record's Full Name
> * If a matching record is found then this elemtn will also link the Quiz Player record to the user Id of the matching user record