# VCCalendar.cmp

## Controller: VCCalendarController.apxc

### View: 
> * Holds the various component views for the calendar, the side panel to show the various actions that can be performed on the calendar, as well as a legend for what the different colors mean on the calendar. 

### Actions:
> * doinit: Makes a callout to the controller to get the picklist values for the different stacks available. This function will also call other helper functions to initialize the other parts of the view.
> * FilterTimeSlots: Gets all time slots that have been created and are associated with a stack.
> * setNeedsApproval: Provides the logic for when an Associate will select an available time-slot for an interview.
> * setApprovalMeeting: Sets the approval ID to the variable in the view.
> * openModel: Generic function to open a given model based on the target buttonId.
> * closeModel: Generic function for closing a given model. 
> * getMeetingStatus: Checks if any ed meetings have been created and displays the update meeting button if meetings exist.
> * getTimeSlotStatus: Checks if any meetings have been created and displays the update meeting button if meetings exist.
> * getMeetingDetails: Get details from existing meetings that can be updated.
> * getAllTimeSlots: Gets all time slots that have been created and adds them to the view.
> * getPendingApprovals: Gets all of the time-slots that are pending approval and adds them to the view. 
> * getProfilePermStatus: Profile status used to determine what elements to display based on Sys Admin permissions.

***
## Overview
The VCCalendar component is the parent component for MeetingCmp and FullCalendar. It holds the calendar displayed in the view, the various buttons to add time-slots, create meetings, and update meetings, as well as a legend for the colors of meetings in the calendar.  

### Breakdown
> * VCCalendar.cmo
> * VCCalendarController.js
> * VCCalendarHelper.js
> * VCCalendar.css

## Detailed Information

### VCCalendar.cmp
The component utilizes aura:if to determine the various screens to show in the component and Lightning:select for the different picklist values to pick the stacks and timeslots. 

### VCCalendarController.js and VCCalendarhelper.js
These two JavaScript files have multiple actions depending on the permissions of the user as well as the button selected. The aura:ifs provided conditional statements. 