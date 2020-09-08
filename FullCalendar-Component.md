## **FullCalendar**

### Controller: FullCalendarController

### View:
> * Calendar view of Meetings

### Actions:
> * afterScriptsLoaded : Calls necessary methods to populate and render the fullCalendar view

---

## Overview

The fullCalendar component makes use of the [FullCalendar](https://fullcalendar.io/docs/v3#toc) Javascript library. The component displays a calendar view of Meeting__c records.

### Breakdown
> * fullCalendar.cmp
> * fullCalendarController.js
> * fullCalendarHelper.js
> * fullCalendar.css
> * FullCalendarController.apxc

## Detailed Information

### fullCalendar.cmp
The component uses the static resource called **FullCalendarJs**, an uploaded .zip of [FullCalendar v3.5.1](https://fullcalendar.io/docs/v3/installation). Possibly due to the size of the uploaded library as well as problems with the **fullcalendar.css** file erroneously uploaded as a text/html MIME type instead of text/css, the calendar will sometimes fail to load, requiring a refresh of the page.

### fullCalendarController.js and fullCalendarHelper.js
These two Javascript files will be automatically called upon successful load of the scripts. They will then interact with the **FullCalendarController.apxc** to get a list of all Meeting__c records before displaying those records in the Calendar. 

### fullCalendar.css
The .css file will change any past events to gray.