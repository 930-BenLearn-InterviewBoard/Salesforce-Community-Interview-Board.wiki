Hello, and welcome to the project. Deploying communities was consistently a difficulty for us, so I am writing this in the hopes of letting our experience assist you. Included here are the basic steps that our team took to deploy the community to our orgs.
This page works under the assumption that you are deploying to your org via XML files from VScode.

***

* Enable Communities in your org (Note that the domain name you pick does not matter)
* Make a community with the name InterviewForce
   * The template must be "build your own"
   * Do not set up a url extension ie the url should just be the base url for the domain that you made
* Activate the community
* In your project files ,change the value between the < siteAdmin > and < siteGuestRecordDefaultOwner > tags with your org username in **\sites\InterviewForce.site-meta.xml
* Run sfdx force:source:deploy --manifest manifest/package.xml -u whateverYourUserNameIs from terminal. If you encounter errors on specific fields or objects, locate and delete the referenced items and then try again with the sfdx command.
* Enable "Allow using standard external profiles for self-registration and user creation" under community settings in setup
   * This will let you make an external user from a contact by navigating to that contact's record page, clicking on the dropdown menu in the top right of the contact summary region of the page, and selecting "Enable custom user"
   * Give yourself a role in the org. Any role will do
   * On the all communities page, click on the workspaces link and navigate to the administration page
   * under the members tab, make sure that the associate profile is in the selected user list (You'll have to change the dropdown from internal to see associate)
* Make sure that your community user has the Associate profile assigned
* In order to actually see anything you have to look at it as a community user, not in the builder because it doesn't have 
    any data so things look empty

***

Please make amendments to this document if you find a method that works better or if you find errors in the steps listed here.

If these steps do not work for you, the troubleshooting approach that has worked for us was to deploy individual groups at a time. This can be done by right clicking on a folder in VScode like "classes" and selecting Deploy source to org. Note that this does not work for all types, objects being one, and anything in the .forceignore file being another.