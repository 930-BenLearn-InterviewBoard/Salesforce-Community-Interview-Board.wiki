**BatchListControllerTest.**

Test for BatchClientlistContoller. 

Methods:
* makeData. Void, no param.  
> * Creates a list of Accounts (Account Object)
> * Creates a list of Batch Clients (Batch_Client__c Object)
> * Relates Accounts to Batch Clients

* testLoadData. Void, no param.
> * Calls the LoadData() method and assert results.

* testFetchBatchClient. Void, no param.
> * Calls the fetchBatchClient() method twice for all and a picklist value and assert results.
