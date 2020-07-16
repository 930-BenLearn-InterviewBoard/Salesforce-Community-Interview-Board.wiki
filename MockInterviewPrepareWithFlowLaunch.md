* Community Home Tab.
* Attributes
> * name="data" type="Meeting__c[]"
> * name="idlist" type="String[]" 
> * name="isModalOpen" type="boolean" default="false" . Show popup or not (FlowHost)
* Accordion component to display a list of Mock Interviews of the logged in associate.
> * Event Init: Calls Apex method GetFutureMockInterviews in Helper.
> * Register event: FlowLaunch: Fired in onmodalopen function. To pass the id of the mock interview to flow controller.
> * Handle event: FlowClose: Action onmodal close, receive from FlowHost component the event to close the pop up window.
* Button with action onmodalopen.
* MockInterviewQuestionPool component to display table with questions of each Mock interview.
* Aura:if component to pop up FlowHost component.