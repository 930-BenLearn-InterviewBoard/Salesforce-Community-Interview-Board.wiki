# **QuestionCreation**

### Controller: QuestionCreationController.

### View: 
> * Input for question
> * Picklist to select type
> * Picklist to select stack
> * Picklist to select meetings (if the user is an admin)
> * Button to submit question
>   * Fires the EmptyComponentEvent

### Attributes:
> * name="DisplayList" type="Boolean"
> * name="isAssociate" type="Boolean" default="true" - Whether to show the ability to add the question to a meeting or not
> * name="meetings" type="Meeting__c[]"
> * name="question" type="String"
> * name="questionStack" type="String"
> * name="questionType" type="String"
> * name="selectedMeetingId" type="String"
> * name="typeMap" type="Map" - Map for type <-> stack
> * name="meetings" type="Meeting__c[]" -  picklist value for all the meetings
> * name="allStacks" type="String[]"/> - picklist value for stack
> * name="availableTypes" type="String[]" - picklist value for type

### Events and Actions:
> * init: Calls helper.loadMeetings, which calls loadAllMeetings method of controller
> * inputQuestion: Validates input and calls helper.saveQuestionHelper, which calls saveQuestion method of controller.
> * meetingChange: Gets the id of the picklist selected meeting

### References
> * InterviewReview Component