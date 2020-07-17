**MeetingTiles**

* Controller: MeetingListController

* View: 
> * Recordeditform showing an individual Meeting.
> * Button to update meeting ( handleClick )

* Attributes: 
> * name="Meeting" type="Meeting__c"
> * name="Location" type="String" default="{!v.Meeting.Location__c}"

* Actions:
> * handleClick: Calls helper updateMeetings, which calls updateMeetings method of controller
