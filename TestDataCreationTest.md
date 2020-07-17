**TestDataCreationTest.**

Test class for TestDataCreation. 

Methods:
* resetTest. Void, no param. 
> * Test the class for Data creation. 
* setup. Void, no param.
> * Method to setup nameMap
* reset. Void, no param.
> * reset all test data records: Calls clear, setup, contacts, participants methods.
* clear. Void, no param.
> * Method to clear current records for objects used in the project
* clientAccount. List of Accounts (Account Object), Integer cnt.
> * Method to make cnt random Client Accounts, up to 100
* batchAccount. List of Accounts (Account Object), Integer cnt.
> * Method to make cnt random Batch Accounts
* contacts. List of Contacts (Contact Object), Integer aCnt, Integer aMin, > * Integer aMax, Integer bCnt, Integer bMin, Integer bMax.
> * Method to generate aMin to aMax Client Contacts per Client Account (number of Accounts = aCnt) as well as generate bMin to bMax Associate Contacts per Batch Account (number of Accounts = bCnt)
* batchClient. Void, List of 'Batch' and 'Client' Accounts (Account Object).
> * Method to generate random number of Batch Client relationships
* meeting. List of a list of sObjects, no param.
> * Method to generate Meetings (1-2 full batch to client, 3-6 1 on 1)
* participants. Void, no param.
> * Method to add participants to the meetings
* questions. Void, List of Meetings(Meeting__c).
> * Method to insert questions in Interview_Question__c
* randPhone. String, no param.
> * Method to generate random phone number
* randBool. Boolean, no param.
> * Method to generate random boolean value
* randDate. DateTime, no param.
> * Method to generate random DateTime


