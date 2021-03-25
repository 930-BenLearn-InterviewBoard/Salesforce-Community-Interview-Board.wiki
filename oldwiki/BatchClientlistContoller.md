**BatchClientlistContoller**

Used in:

* Aura Components:
> * BatchClientlist.

Methods:

* LoadData: Returns a Page Wrapper used to format a list of Batch Clients
> * Input: Decimal Page Number, Integer Records to Display 
> * Returns Page Wrapper

* fetchBatchClient: Returns a Page Wrapper used to retrieve the Batch Clients.
> * Input: Decimal Page Number, Integer Records to Display 
> * Returns Page Wrapper

Wrapper Class:

* Page Wrapper: Creates a wrapper class with @AuraEnabled Properties.
> * Components: Integer Page Size, Integer Page, Integer Total, List[] Batch_Client__c, List[] Account