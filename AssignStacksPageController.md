**AssignStacksPageController.**

Used in:

* Aura Components:
> * [AssignStacksPage.](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/AssignStacksPage)

Methods:

* AssociateSearch: returns Contact Ids and Names linked to a Associate's Name.
> * Input: String Associate Name
> * Returns List<Contact>.

* StackSearch: returns Stack Ids and Names linked to a Stack's Name.
> * Input: String Stack Name
> * Returns List<Stack>.

* SetUserStack: Assigns a user to a stack by creating a User_Stack__c record using input values
> * Inputs: String Stack ID, String Associate(Contact) ID
> * Will cause UserStackTrigger to activate
