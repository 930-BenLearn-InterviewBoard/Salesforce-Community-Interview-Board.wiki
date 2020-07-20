**TestDataCreation**

Methods:
* setup
> * No Args
> * Void
> * Method to setup nameMap
* reset
> * No Args
> * Void
> * reset all test data records: Calls clear, setup, contacts, participants methods.
* clear
> * No Args	
> * Void	
> * Method to clear current records for objects used in the projectx
* clientAccount
> * Integer cnt
> * List<Account>	
> * Method to make cnt random Client Accounts, up to 100
* batchAccount
> * Integer cnt	
> * List<Account>	
> * Method to make cnt random Batch Accounts
* contacts
> * Integer aCnt, Integer aMin, Integer aMax,Integer bCnt, Integer bMin, Integer bMax
> * List<Contact>	
> * Method to generate aMin to aMax Client Contacts per Client Account (number of Accounts = aCnt) as well as generate bMin to bMax Associate Contacts per Batch Account (number of Accounts = bCnt)
* batchClient
> * List<Account> bat, List<Account> cli
> * Void	
> * Method to generate random number of Batch Client relationships
* meeting
> * No Args	
> * List<List<sObject>>	
> * Method to generate Meetings (1-2 full batch to client, 3-6 1 on 1)
* participants
> * No Args
> * Void	
> * Method to add participants to the meetings
* questions
> * List<Meeting__c> meets	
> * Void	
> * Method to insert questions in Interview_Question__c
* randPhone
> * No Args	
> * String	
> * Method to generate random phone number
* randBool
> * No Args	
> * Boolean	
> * Method to generate random boolean value
* randDate
> * No Args	
> * DateTime	
> * Method to generate random DateTime

