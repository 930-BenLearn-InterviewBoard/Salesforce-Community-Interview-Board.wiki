**FlowHost**

* Child Component of MockInterviewPrepareWithFlowLaunch and MockInterviewFlowLaunchHost.
* Attributes:
> * name="MockId" type="String". Input argument of Mock_Interview_Flow.
* Handle event FlowLaunch, fired on parents. Action launchFlow. Set the parameters for the flow called Mock_Interview_Flow and runs it.
* Action onstatuschange: Closes the popup when last screen of the flow.
* Close button: onmodalclose, closes the popup when clicked.
