**CreateMeetingApexContTest.**

Test class for CreateMeetingApexCont. 

Methods:
* makeBatches. Integer cnt.  
> * Creates a list of Batch Accounts with Batch RecordType (Account Object)

* makeAssociates. Integer cnt, Integer ascCnt.  
> * Calls the makeBatches method and retrieves the Accounts
> * Creates a list of Associate Contacts with Associate RecordType (Contact Object)
> * Relates them to Accounts 

* makeClients. Integer cnt.  
> * Creates a list of Client Contacts and their respective Accounts (Account and Contact Objects)

* getAllTest. Void, no param.
> * Calls the makeClients and makeAssociates methods.
> * Calls the getAll() method and assert results.

* createMeetingTest. Void, no param.
> * Calls the makeClients and makeAssociates methods.
> * Creates a Test Meeting (Meeting__c Object) 
> * Calls the createMeeting() method and assert results.

* createMeetingAllBatchTest. Void, no param.
> * Calls the makeClients and makeAssociates methods.
> * Creates a Test Meeting (Meeting__c Object) 
> * Calls the createMeetingAllBatch() method three times with varying inputs and assert results.

* createMeetingNullTest. Void, no param.
> * Null Test
> * Calls the makeClients and makeAssociates methods.
> * Calls the createMeeting() method three times with varying inputs and assert results.

* createMeetingAllBatchNullTest. Void, no param.
> * Null Test
> * Calls the makeClients and makeAssociates methods.
> * Calls the createMeetingAllBatch() method three times with varying inputs and assert results.
