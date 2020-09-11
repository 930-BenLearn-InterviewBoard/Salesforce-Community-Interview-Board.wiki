## **AssociateInfo**

### Controller: [AssociateInfoController](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/AssociateInfoController)

### View: 
> * RecordForm For Contact Object

### Attributes:
> * name="recordId" type="String" : Record ID of selected contact
> * name="fields" type="String[]" default="['Name','AccountId','Title','MobilePhone','Email','MailingAddres

### Actions:
> * Init : Call getContact Method of controller

### Events:
> * Handles:
>   * AssociateName: action="{!c.handleEvent} : Set record Id [Go to](https://github.com/revaturelabs/Interview-Board-Frontend/wiki/AssociateName-(APPLICATION-EVENT))


