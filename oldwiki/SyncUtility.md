**SyncUtility.**

Used in:

* Classes:
> * SyncSchedule.
> * SyncController.

Methods:

* formatDate: Returns a Date variable from the given date string.
> * Input: String dateToParse, date string to parse into Date variable
> * Return: Date, parsed date.

* getData: Performs all callout operations to the Caliber API and gets all batch and associate per batch information.
> * Input: None.
> * Return: None.

* compareContacts: Compares the associates received from Caliber with the existing associates from out database, returns only the new associates.
> * Input: List<Contact[]> listOuter, contacts returned from Caliber.
> * Return: Contact[], list of associates to be added to our database.

* compareBatches: Compares the batches received from Caliber with the existing batches from out database, returns only the new batches.
> * Input: Accout[] listOuter, batches returned from Caliber.
> * Return: Account[], list of batches to be added to our database.

* matchAssociateToBatch: Once batches have been added to our database, set AccountId for the associates of those batches that are about to be added to the database.
> * Input: Contact[] associates, associates to be matches to a batch.
> * Return: None.

* updateDatabase: Adds all new batches and associates from Caliber to our database.
> * Input: None.
> * Return: List<Integer>, list of data inserted to the database (amount of batches and amount of associates).