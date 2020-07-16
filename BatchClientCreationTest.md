**BatchClientCreationTest.**

Test class for BatchClientCreationController. 

Methods:
* createRecords. Void, no param.  
> * Creates Account records with appropriate RecordType for both Client RecordType and Batch RecordType (Account Object)

* testMethod1. Void, no param.
> * Calls the getBatchAccounts() method and assert results.

* testMethod2. Void, no param.
> * Calls the getClientAccounts() method and assert results.

* testMethod3. Void, no param.
> * Gets Accounts of different RecordTypes and their Ids
> * Calls the createBatchClientObj() method
> * Finds the new Record and assert results.
