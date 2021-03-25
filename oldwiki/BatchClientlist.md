**BatchClientlist**

* Controller: BatchClientlistContoller

* View: 
> * Picklist of batches to select from.
> * Picklist for number of records to show.
> * Table to show data of batch.

* Attributes:
> * name="BatchClient" type="Batch_Client__c[]"
> * name="page" type="integer" description="using for store page Number"
> * name="pages" type="integer" description="using for store All Pages page Number"
> * name="total" type="integer" description="total records count store "
> * name="Batches" type="Account[]" description="List of Batches for drop-down"

* Events and Actions:
> * init: doinit calls helper getBatchData which calls fetchBatchClient method of controller.
> * Navigate: Table pagination
> * onSelectChange: Change the values of table when selected value in picklist changes


