# What class does
This class synchronizes between the external API [(Caliber)](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/Caliber-API) and the internal Database

Items Synced are Associate Contacts and Batch Accounts.

# Attributes
no public attributes
## default String baseURL
  The API endpoint to use for data retrieval.

# Methods
## public void getData()
  Accesses different endpoint to the caliber API. called by updateDatabase. Potentially should be made private.
## public List<Integer> updateDatabase()
  Pulls data from the API endpoint to retrieve Associates(contacts) and Batches(accounts). Does an insert for new records, does not update any existing records that match data from the API.
## 
