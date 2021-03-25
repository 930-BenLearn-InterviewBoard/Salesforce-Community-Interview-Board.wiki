# CongratulationsBoardController Class

## Class Purpose
This is the controller for the CongratulationsBoard Aura Component.

## Attributes
No public attributes.

## Methods
### public static List<AssociateClientWrapper> getAssociateList()
This is the main method of the class. It is @AuraEnabled and returns a wrapper list which contains the information to be displayed in the data table in the CongratulationsBoard component. 

### public static List<RecordType> getRecordTypes()
Returns a list of record types. The first entry in the list is the Associate record type of the Contact object. The second entry is the Client record type of the Account object. Used by getAssociateList method.

### public static Date getMostRecentMonday(Date inputDate)
Returns a Date that corresponds to the most recent Monday (relative to inputDate). (e.g. if 03/24/2021 is a Wednesday, the most recent Monday is 03/22/2021.) If inputDate corresponds to a Monday, it returns itself. Used by getAssociateList method.

## Inner Class: AssociateClientWrapper
This acts as a wrapper class which contains an Associate's Id, the Associate's name, the date they were selected, and the Client's name. Necessary because the <lightning:dataTable> in the CongratulationsBoard component cannot display fields from a parent object directly (i.e. the Client's name).  
### Properties:
- public Id associateId
- public String associateName
- public String clientName
- public Date dateSelected
### Methods:
#### public AssociateClientWrapper(Contact associate, String clientName)
Basic constructor that sets the parameters based off of the given Associate record and Client name. All properties are @AuraEnabled.