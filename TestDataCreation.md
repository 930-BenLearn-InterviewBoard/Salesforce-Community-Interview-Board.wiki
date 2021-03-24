# TestDataCreation
_Note: was commented out of package.xml??_

***
This class is meant to load UAT data into the org. All functions are for creating UAT data only and this class should not be part of any production deployments. 

# Attributes/Fields
* no public fields

# Methods
## `public static void reset()`
Clears out **ALL**(not just UAT) data for the specified sObjects in clear() from the org and then puts UAT data for those objects into the org.
## `public static void clear()`
Removes **ALL** data in the org from these objects: 
* Interview_Question__c
* Meeting_Participant__c
* Meeting__c
* Contact
* Batch_Client__c
* Account

## `public static List<Account> clientAccount(Integer cnt)`
Creates `cnt` random UAT **CLIENT** Account records, inserts them into the database, and also returns them.

## `public static List<Account> batchAccount(Integer cnt)`
Creates `cnt` random UAT **BATCH** Account records, inserts them into the database, and also returns them.

## `public static List<Contact> contacts(Integer aCnt, Integer aMin, Integer aMax, Integer bCnt, Integer bMin, Integer bMax)`
* Creates `aMin` to `aMax` contacts for `aCnt` UAT **NEW INSERTED CLIENT** Accounts.
* Creates `bMin` to `bMax` contacts for `bCnt` UAT **NEW INSERTED BATCH** Accounts.
* Inserts the UAT contacts into the database, and returns all UAT contacts created.

## `public static void batchClient(List<Account> bat, List<Account> cli)`
* Creates UAT junction objects to connect `bat` batch Accounts to `cli` client accounts. All clients will have at least one batch.

## `public static List<List<sObject>> meeting()`
* Creates and inserts some UAT meetings BUT returns a list of lists of sObjects: [new Meeting__c list, existing Batch_Client__c junctions, existing Intervention 1-on-1's Meeting__c, existing Batch Interventions Meeting__c, existing Interview 1-on-1's Meeting__c, existing Batch Interviews Meeting__c]

## `public static void participants()`
Creates and inserts UAT Meeting_Participant__c junction objects, and updates each Meeting__c with the UAT (client) Account.

# TODO
## `public static void questions(List<Meeting__c> meets)`
Creates and inserts UAT questions for each Meeting__c created by meeting().