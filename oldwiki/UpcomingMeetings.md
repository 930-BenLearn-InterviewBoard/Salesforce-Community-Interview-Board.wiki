**UpcomingMeetings**

* Community Home Tab.
* Attributes:
> * name="data" type="Meeting__c[]"
> * name="columns" type="List".
> * name="isLoading" type="Boolean" default="true"
* Accordion component to display a list of Interviews of the logged in associate.
> * Event: Init.
* Controller: Init calls helper function.
* Helper: Set data to display in component view. Call controller method GetUpcomingMeetings.  And Error control.
