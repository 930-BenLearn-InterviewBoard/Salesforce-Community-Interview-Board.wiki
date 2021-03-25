#  **ProfileComponent:**

## View:

> * This component will display Name of Current User.
> * It also calling the “ChildComponent.cmp”  to display Stack, Primary_Tech and Sub_Tech.

## Actions:

> * doInit: Makes callout to “ProfileComponentController.js” which is further making callout to “ProfileComponentHelper.js” which will get Username, Stack, Primary_Tech and Sub_Tech Information and related score.
> * ProfileComponent is also making call to “Child Component” which is used to display values inside each Map returned from Apex Controller.

## Overview:

> The ProfileComponent is used to display login User Information and also the scores related to user.

## Breakdown:

> * ProfileComponent.cmp
> * ProfileComponentController.js
> * ProfileComponentHelper.js
> * ProfileComponent.css

## Detailed Information:

* ProfileComponent.cmp
> Component is Utilizes the lightning:Card to display all the information along with the custom profile icon and it is also using aura:Iteration to display the all the values of map.

* ProfileComponentController.js and ProfileComponentHelper.js

> These two JavaScript files have multiple function which is used to callout the methods in Apex Controller to find all information that we want to display in component.

* ProfileComponent.css
> This component is used to style the way information is displayed in ProfileComponent.
