**SyncController**

Used in:

* Aura Components:
> * ScheduleSync.

Methods:
* updateFromAura: Aura enabled method that instantiates the SyncUtilityClass to allow update on demand.
> * Input: None
> * Return: None.

* setCRONExpression: Aura enabled method to cancel any existing scheduled Apex Jobs, and create a new scheduled job with the given user input.
> * Input: String newCRON, CRON expression to be used for new schedule.
> * Return: None.

* getCRONExpression: Aura enabled method that returns information about the currently scheduled job.
> * Input: None.
> * Return: String[], an array which holds the values for Hour, Minutes, Day of Week, and User's Time Zone, respectively.