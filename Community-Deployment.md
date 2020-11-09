Hello, and welcome to the project. Deploying communities was consistently a difficulty for us, so I am writing this in the hopes of letting our experience assist you. Included here are the basic steps that our team took to deploy the community to our orgs.
This page works under the assumption that you are deploying to your org via XML files from VScode.

***

* Enable Communities in your org (Note that the domain name you pick does not matter)
* Make a community with the name InterviewForce
   * The template must be "build your own"
   * Do not set up a url extension ie the url should just be the base url for the domain that you made
* Activate the community
* Enable DevHub and packaging to avoid Packaging2PackageVersion error when deploying
* Enter remote site settings and create a new remote site for the Twinword_API with URL https://rapidapi.p.rapidapi.com
* In your project files ,change the value between the < siteAdmin > and < siteGuestRecordDefaultOwner > tags with your org username in **\sites\InterviewForce.site-meta.xml
* Run sfdx force:source:deploy --manifest manifest/package.xml -u whateverYourUserNameIs from terminal. If you encounter errors on specific fields or objects, locate and delete the referenced items and then try again with the sfdx command.
* Give yourself a role in the org. Any role will do
* On the all communities page, click on the workspaces link and navigate to the administration page
   * under the members tab, make sure that the associate profile is in the selected user list (You'll have to change the dropdown from internal to see associate)
* On the all communities page, click on the builder link and publish the site
* Make sure that your community user has the Associate profile assigned
* In order to actually see anything you have to look at it as a community user, not in the builder because it doesn't have 
    any data so things look empty

***

Please make amendments to this document if you find a method that works better or if you find errors in the steps listed here.

If these steps do not work for you, the troubleshooting approach that has worked for us was to deploy individual groups at a time. This can be done by right clicking on a folder in VScode like "classes" and selecting Deploy source to org. Note that this does not work for all types, objects being one, and anything in the .forceignore file being another.