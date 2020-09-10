**Test class for VCCallendarController.**

Methods:

* TestGetTypePicklistValues: No Parameters, Void return
> * Test picklist values for Stack type

* TestGetMeetings: No Parameters, Void Return
> * Test getMeetings function to retrieve scheduled meetings

* TestGetTimeSlots: No Parameters, Void Return
> * Test getTimeSlots function for available time slots

* TestGetFilteredTimeSlots: No Parameters, Void Return
> * Test getFilteredTimeSLots function to retrieve time slots based on a filter value

* TestGetNeedsApprovalTimeSlots: No Parameters, Void Return
> * Test geNeedsApporovalTimeSlots function for retrieving time slots awaiting approval

* TestSetNeedsApprovalTimeSlots: No Parameters, Void Return
> * Test seNeedsApporovalTimeSlots function for changing time slots' statuses to awaiting approval

* TestGetApprovalId: No Parameters, Void Return
> * Test getApprovalId function for getting the id associated with time slots awaiting approval

* TestGetId: No Parameters, Void Return
> * Test getID function for getting the id associated with a scheduled meeting

* TestHasScheduledMeetings: No Parameters, Void Return
> * Test hasScheduledMeetings function for determining whether the org has meetings scheduled

* TestHasUnScheduledTimeSlots: No Parameters, Void Return
> * Test hasUnScheduledTimeSlots function for determining whether the org has time slots that have not yet been approved and converted to meetings

* TestGetProfilePerm: No Parameters, Void Return
> * Test getProfilePerm function to determine whether the current user has the AdminPermission custom permission assigned