# The Congratulations Board (WIP)
## Overview
Multiple things are required for the Congratulations Board to operate as intended. This is a general overview of them.

## Aura Components
- CongratulationsBoard
- AssociateSelection
- CongratulationsBoardContainer
- showConfettiCMP
- congratsText

## Events
- AddToCongratsBoard

## Static Resources
- confetti.js

## Apex Classes
- CongratulationsBoardController
- CongratulationsBoardcontrollerTest
- AssociateSelectionController
- AssociateSelectionControllerTest

## Processes
- Generate_date_when_selected

## Related Fields
- Date_Selected__c
    - Date field on Contact object.
    - Holds the date the Associate was selected.
    - Automatically set to the current date when  
      the Client__c field is populated.
- Client__c
    - Lookup(Account) field on Contact object.
    - Represents the client an associate has been selected by.
    - Only takes Accounts of the Client record type.
