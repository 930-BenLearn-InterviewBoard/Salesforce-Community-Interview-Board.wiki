# TestDataCreation
Note: was commented out of package.xml??

# Attributes/Fields
* no public fields

# Methods
## `public static void reset()`
Seems to clear out the data (see list in clear) from the org and then puts new information for those objects back in.
## `public static void clear()`
Removes all data in the org from these objects: 
* Interview_Question__c
* Meeting_Participant__c
* Meeting__c
* Contact
* Batch_Client__c
* Account

## `public static List<Account> clientAccount(Integer cnt)`
Creates `cnt` random **CLIENT** Account records, inserts them into the database, and also returns them.

## `public static List<Account> batchAccount(Integer cnt)`
Creates `cnt` random **BATCH** Account records, inserts them into the database, and also returns them.

## `public static List<Contact> contacts(Integer aCnt, Integer aMin, Integer aMax, Integer bCnt, Integer bMin, Integer bMax)`
* Creates `aMin` to `aMax` contacts for `aCnt` **NEW INSERTED CLIENT** Accounts.
* Creates `bMin` to `bMax` contacts for `bCnt` **NEW INSERTED BATCH** Accounts.
* Inserts the contacts into the database, and returns all contacts created.

## `public static void batchClient(List<Account> bat, List<Account> cli)`
* Creates junction objects to connect `bat` batch Accounts to `cli` client accounts. All clients will have at least one batch.

## `public static List<List<sObject>> meeting()`
* Creates and inserts some meetings BUT returns a list of lists of sObjects: [new Meeting__c list, existing Batch_Client__c junctions, existing Intervention 1-on-1's Meeting__c, existing Batch Interventions Meeting__c, existing Interview 1-on-1's Meeting__c, existing Batch Interviews Meeting__c]

## `public static void participants()`
Creates and inserts Meeting_Participant__c junction objects, and updates Meeting__c with (client) Account.