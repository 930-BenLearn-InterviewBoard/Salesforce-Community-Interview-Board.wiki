**AssociateMeetingsControllerTest.**

Test class for AssociateMeetingController. 

Methods:
* testAsCommunityUser. Void, no param. 
> * Creates a community user and then use System.runAs() to run the test as that user. 
> * Creates Test Meetings (Meeting Object)
> * Associates user to meetings ( Meeting_Participant object)
> * Creates Questions (Question Object)
> * Relates Questions to Meetings and insert the relation (Interview_Question__c Object)
> * Calls AssociateMeetingController methods and assert results.

* testAsAdminUser. Void, no param. 
> * Creates a community user and then use System.runAs() to run the test as that user. 
> * Creates Test Meetings (Meeting Object)
> * Associates user to meetings ( Meeting_Participant object)
> * Creates Questions (Question Object)
> * Relates Questions to Meetings and insert the relation (Interview_Question__c Object)
> * Creates a Test Meeting as Admin (Meeting__c)
> * Calls AssociateMeetingController.GetPastInterviews() method as the System Admin and asserts results.