ScheduleSync

Location: 

* Interview Board Salesforce App

Attributes:

* Hours (String) - Hour string from user input
* Minutes (String) - Minute string from user input
* DayOfWeek (String) - Day of week string from user input
* oldHours (String) - Hour string for current job
* oldMinutes (String) - Minute string from current job
* oldDayOfWeek (String) - Day of week string from current job
* timeZone (String) - Time zone of current job
* timeRetrieved (Boolean) - True if time retrieved from server
* noJob (Boolean) - True if no job is currently scheduled
* error (Boolean) - True if an error has been returned from server
* updateSuccess (Boolean) - True if updating job time has been successful.

Controller:

* updateSchedule - Schedule new sync job at the selected time and display on page. Called on init.
* getSchedule - Calls helper method to fetch current job schedule time

Helper:

* fetchSchedule - Fetches current scheduled sync job time from server