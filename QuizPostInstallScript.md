# **QuizPostInstallScript**

This is an Apex class that handles post-installation logic within the Quiz App.

## Methods

* **onInstall:** Checks to see if the user has a previous version of the Quiz App installed. If not, it calls the method that initiates a fresh install.

<br/>  
<br/>  

* **doFreshInstall:** Creates sample [Quiz_Question](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Question__c) and [Quiz Session](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Quiz_Session__c) data then adds the sample question to the sample session.