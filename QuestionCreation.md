# **QuestionCreation**

### Controller: QuestionCreationController.

### View: 
> * Input for subject and question
> * Picklist to select meetings
> * Button to submit question

### Attributes:
> * name="subject" type="String"
> * name="question" type="String"
> * name="meetings" type="Meeting__c[]"
> * name="selectedMeetingId" type="String"

### Events and Actions:
> * init: Calls helper.loadMeetings, which calls loadAllMeetings method of controller
> * inputQuestion: Validates input and calls helper.saveQuestionHelper, which calls saveQuestion method of controller.
> * meetingChange: Gets the id of the picklist selected meeting
