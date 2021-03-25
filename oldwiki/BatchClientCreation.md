**BatchClientCreation**

* Controller: BatchClientCreationController

* View: 
> * Picklist with all Batch Accounts
> * Picklist with all Client Accounts
> * Button to create Batch Client"

* Attributes: 
> * name=""batchClientName"" type=""String""
> * name=""selectedBatchId"" type=""String""
> * name=""selectedClientId"" type=""String""
> * name=""batchAccounts"" type=""Account[]""
> * name=""clientAccounts"" type=""Account[]"""

* Events and Actions:
> * init:  call helper functions, which call getBatchAccounts and getClientAccounts methods
> * batchChange: Select Id of picklist value
> * clientChange: Select Id of picklist value
> * submitBtn: Controls both picklist values were selected and submit record in the helper








