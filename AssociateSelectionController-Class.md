# AssociateSelectionController Class

## Class Purpose
This is the controller for the [AssociateSelection Aura component](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/AssociateSelection-Component), which allows an administrator to add an associate to the Congratulations Board.

## Attributes
No public attributes.

## Methods
### public static List<RecordType> getRecordTypes()
Returns a list of record types. The first entry in the list is the Associate record type of the Contact object. The second entry is the Client record type of the Account object. Used by getPicklistLists method.

### public static List<List<SObject>> getPicklistLists()
This is the method that queries for the Associate (Contact) and Client (Account) records which will be displayed in the Associate and Client picklists. It is @AuraEnabled and is called when the AssociateSelection component is initialized. It returns a list of lists of sObjects. The first list contains the associates, while the second contains the clients. Only associates that have not already been selected are included in the associate picklist. 

### public static Boolean linkAssociateToClient(Id associateId, Id clientId)
This method queries for the associate whose Id is equal to associateId. Then, it sets the custom Client field of said associate to clientId and updates the record in the database. If the update is successful, the method returns true. Otherwise, it returns false. This method is @AuraEnabled and is called when the Admin clicks the "Add Associate" button. This has the effect of adding the associate to the board. 