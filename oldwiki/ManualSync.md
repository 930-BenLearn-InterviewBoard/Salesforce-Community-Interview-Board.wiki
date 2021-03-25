ManualSync

Location: 

* Interview Board Salesforce App

Attributes:

* isLoading (Boolean) - True if waiting on response from server
* isSuccess (Boolean) - True if successful response from server
* isError (Boolean) - True if response from server is error
* batches (String) - Holds number of batches updates
* associates (String) - Holds number of associates updated
* time (String) - Holds time taken to complete update

Controller:

* manualSync - Triggers manual syncronization with Caliber. Outputs number of added batches and associates and time taken to screen.