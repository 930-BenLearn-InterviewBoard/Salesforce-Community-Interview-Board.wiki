# The Congratulations Board
## Overview
The Congratulations Board is a table that displays associates for seven days after they are selected by a client. It shows the associate's name, the client that selected them, and the date they were selected. An administrator can add associates to the Board as they are selected. This wiki page provides an overview of the composition of the Board and other relevant information.

## Location
The Congratulations Board is accessible via the Administration tab in the Interview Board Administration application. It is currently in the ninth tab. The tabs are defined in the InterviewForceComponent component.

## Aura Components
- CongratulationsBoardContainer
    - This is the container for the CongratulationsBoard and AssociateSelection components. It also handles the AddToCongratsBoard event,
      effectively refreshing the Board whenever a new Associate is added. 
- [AssociateSelection](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/AssociateSelection-Component)
    - This component allows a user to add an Associate to the Congratulations Board. It contains two dropdown lists: one for
      choosing an Associate and one for choosing the Client that selected them. It also includes an "Add Associate" button that uses
      the selected Associate and Client to add someone to the Board. Fires the AddToCongratsBoard event.
- [CongratulationsBoard](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/CongratulationsBoard-Component)
    - This contains the data table used as the Congratulations Board, along with the congratsText and showConfettiCMP components.
- showConfettiCMP
    - This component controls the confetti. Uses the confetti.js static resource.
- congratsText
    - This component is used for the header of the table. Uses the confetti.js static resource.

## Events
- AddToCongratsBoard
    - Custom COMPONENT event intended to work with the CongratulationsBoardContainer component to refresh the CongratulationsBoard component after an associate is added to the Board.

## Static Resources
- confetti.js
    - Contains the code that controls the confetti.

## Apex Classes
- [CongratulationsBoardController](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/CongratulationsBoardController-Class)
- CongratulationsBoardcontrollerTest
- [AssociateSelectionController](https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/wiki/AssociateSelectionController-Class)
- AssociateSelectionControllerTest

## Processes
- Generate_date_when_selected
    - When the Client field on the Contact object is filled, the Date Selected field is automatically populated with today's date. 

## Related Fields
- Date Selected (Date_Selected__c)
    - Date field on Contact object.
    - Holds the date the Associate was selected.
- Client (Client__c)
    - Lookup(Account) field on Contact object.
    - Represents the client an associate has been selected by.
    - Only takes Accounts of the Client record type.
