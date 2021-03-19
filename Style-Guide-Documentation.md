## "Programs must be written for people to read, and only incidentally for machines to execute"
_Structure and Interpretation of Computer Programs, by Hal Abelson_
***
It is important to write in comments in your code to explain what exactly your code is doing. This will help both:
 - Your fellow coders
 - Yourself when you look at your old code

Comments should be used for: private methods, strange code (that doesn't document itself, EG long one liners, strange ways of doing things), materials referenced when creating the class. 
The wiki should be used for: public methods & attributes, file descriptions.
The wiki should not be used for files in aura component bundles (as those have auradoc files.)

While coding, if you are using other files that are either poorly documented or undocumented, consider updating or creating the page for the file.

Here are links to the style guides for Javascript, Apex, and Aura components:

Javascript:
https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/blob/2009-dev/JSStyleGuide.js

Apex:
https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/blob/2009-dev/ClassStyleGuide.cls

Aura:
https://github.com/930-BenLearn-InterviewBoard/Salesforce-Community-Interview-Board/blob/2009-dev/AuraStyleGuide.cmp

Specifically for aura components:
*  [Use the .auradoc file to say the attributes/methods visible, and what the component surfaces and shows to others.](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/docs_auradoc.htm)
*  [Use the "description" attribute on components that support the attribute.] (https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/docs_specs.htm)
*  If the attribute/method on component is supposed to be used, set access to global.