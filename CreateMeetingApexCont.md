CreateMeetingApexCont.

Used in:

* Aura Components:
> *  CreateMeeting

Methods:

* getAll: Returns a list of lists of Clients, Associates and Batch Objects to the JavaScript Controller.
> * No input parameters
> * Returns List of Lists of Account and Contact.

* getBatches: Returns a list of batches and if nothing's there, returns an empty list 
* > No input parameters.
* > Returns List of Account.

* getAssociates: Returns a list of Associates and if nothing's there, returns an empty list 
* > No input parameters
* > Returns List of Contact.

* getClients: Returns a list of Clients and if nothing's there, returns an empty list 
* > No input parameters
* > Returns List of Contact.

* createMeeting: Creates and returns a 1-1 Meeting
* > Input: Meeting__c Meeting , String Interviewer, String Associate
* > Returns a Meeting__c

* createMeetingAllBatch: Creates and returns a Batch Meeting
* > Input: Meeting__c Meeting , String Interviewer, String Associate, List of Associates(Full Batch)
* > Returns a Meeting__c