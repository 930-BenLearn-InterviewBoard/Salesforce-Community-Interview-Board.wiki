## **techDisplay**

### Controller: techDisplayController

### View: 
> * The Challenge Board and related buttons

### Attributes:
> * name="primeTech" type="Primary_Tech__c[]"
> * name="subTech" type="Sub_Tech__c[]"
> * name="ChallengeItems" type="Challenge__c[]"
> * name="ChallengeDisplay" type="Challenge__c[]"
> * name="clicked" type="boolean" default="false"
> * name="clickedTwo" type="boolean" default="false"
> * name="Err" type="String" default="There are no challenges"
> * name="ErrBool" type="Boolean" default="false"

### Actions:
> * init : Call loadTech Method of controller

### Events:
> * Handles:
>   * getSub: action="{!c.loadSub} : Sets the subTech parameter to the subTech attribute
>   * getCur: action="{!c.showCur} : Sets the challenge parameter to the ChallengeDisplay attribute
