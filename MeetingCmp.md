# MeetingCmp

## Controller: MeetingController

### View:
> * Conditional view of different options to view/create Meetings

### Actions:
> * doInit: Makes callout to apex controller 'MeetingController' to get boolean return value.
> * goToMeeting: Action that passes a meetingId parameter to the getEvent Method in 'MeetingController' and opens the Google Meets room in a new tab.
> * createGoogleMeets:  Action to get values from component UI and pass them to Meeting Component Apex controller, creating related google meets meeting.
> * setStack: Action that sets the value of the stack in the meetingCmp User interface.
> * confirmTimeslot: Action to send start time, end time, and stack to meetingController to create new time slots.


***
## Overview
The MeetingCmp is a child component of VCCalendar component and makes up the content of the Meeting Modal that gives the user the ability to view details about upcoming Meetings. Depending on the user's profile, the user will either be able to view their meetings or view and edit their meetings. 

### Breakdown
 > * MeetingCmp.cmp
 > * MeetingCmpController.js
 > * MeetingCmpHelper.js
 > * MeetingController.apxc

## Detailed Information

### MeetingCmp.cmp
The component utilizes Lightning Data Service, specifically _<lightning:recordViewForm>_ and _<lightning:recordEditForm>_, to create and view **Meeting__c** records. Depending on conditions that are determined in the component's parent component - **VCCalendar.cmp** - different versions of the Lightning Data Service features are displayed.

### MeetingCmpController.js and MeetingCmpHelper.js
These two JavaScript files have multiple actions depending on the button selected by the user and the conditional statements sent into MeetingCmp from **VCCalendar.cmp**. The actions within these JavaScript files send information to the MeetingController.apxc and assist it in sending an Api callout to Google Meets to create a new Google Meets meeting. 

