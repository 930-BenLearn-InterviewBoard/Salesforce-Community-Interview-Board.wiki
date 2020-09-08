## **FullCalendar**

### Controller: FullCalendarController

### View:
> * Calendar view of Meetings

### Actions:
> * afterScriptsLoaded : Calls necessary methods to populate and render the FullCalendar view
> * loadDataToCalendar : Method that fills in necessary variables to successfully render the FullCalendar as well as adding in event click functionality (with redirect to record detail page) and event render (to add classes for styling).
> * transformToFullCalendarFormat : Adds all meetings as events in the calendar while adding the necessary string to URL to set classes in loadDataToCalendar.
> * fetchEvents : Calls the getMeetings function in the Apex Controller and calls the necessary helper functions to render the FullCalendar.cmp

---

## Overview

The FullCalendar component makes use of the [FullCalendar](https://fullcalendar.io/docs/v3#toc) Javascript library. The component displays a calendar view of Meeting__c records.

### Breakdown
> * FullCalendar.cmp
> * FullCalendarController.js
> * FullCalendarHelper.js
> * FullCalendar.css
> * FullCalendarController.apxc

## Detailed Information

### FullCalendar.cmp
The component uses the static resource called **FullCalendarJs**, an uploaded .zip of [FullCalendar v3.5.1](https://fullcalendar.io/docs/v3/installation). Possibly due to the size of the uploaded library as well as problems with the **fullcalendar.css** file erroneously uploaded as a text/html MIME type instead of text/css, the calendar will sometimes fail to load, requiring a refresh of the page.

### FullCalendarController.js and FullCalendarHelper.js
These two Javascript files will be automatically called upon successful load of the scripts. They will then interact with the **FullCalendarController.apxc** to get a list of all Meeting__c records before displaying those records in the Calendar. 

### FullCalendar.css
The .css file will change any past events to dark gray, not scheduled events to light gray, awaiting approval events to blue, and scheduled events to orange.