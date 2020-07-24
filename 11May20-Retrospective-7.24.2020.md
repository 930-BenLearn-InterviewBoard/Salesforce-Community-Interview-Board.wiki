## What went well?

* Dividing into smaller groups helped get a lot done quickly. 
* The method of preparing for our presentations where we write a script beforehand and practice over multiple repetitions was very effective in getting us ready for the presentation. Good communication as a team over changes occurring in GitHub
* Using scratch orgs helped make deployments much easier.
* Not using package based development ended up being a good move, no major snags.

## What didn’t go so well?

* Some edge cases or more specific requirements didn’t make the final project. For example, currently associates can’t delete mock interviews
* Pulling source from orgs can replace data in your project files that you have tried to delete. For example, person A deletes object A__c from their xml file and pushes this code to GitHub, when person B pulls this source, then subsequently retrieves source from their org the deleted object will be replaced.
* It would have been helpful to have a completed Data Model and design that was consistent from the beginning so there is less confusion
* It would have been helpful to spend more time in the beginning of the project making sure everyone understands the design and goals of the project and what their components were intended to do.
* Writing tests too early: A fair amount of effort was put into writing tests too early. When changes needed to be made to the Apex classes, the tests needed to be changed too. 
* We didn’t always follow best practices. Things such as adding business logic to helpers ended up getting put on the backburner after originally writing it in the controller to save time.
* Trying to keep a consistent style across code. This helps others read your code. 
Add more comments, write self documenting code.

## What have we learned?

* We learned a lot about deploying communities (we wrote steps to deploy ours in another wiki page).
* We learned through dividing up into smaller groups that paired programming can be a fun and effective way to program.
* We learned a lot about how to use git and merging conflicts.
* We got a lot of good practice in designing and constructing Aura components. Repetition is helpful.
* Salesforce is awesome because there are so many very powerful tools built in. However, it also takes a lot of knowledge to pick the right one and implement it correctly. You are also somewhat limited if you want to change the way something works.
* You cannot make a callout after a DML operation in Apex!!!
* Apex controllers for Aura components default to “with sharing”!

## What still puzzles me?

* Git. The more you learn about it, the less you think you know about it.
* Parsing API responses. Handling JSON in Apex can be difficult, especially when there are nested components.
* Why is Caliber built the way it is? The associate endpoint does not return all the associates nor does it specify which batch the associate belongs to. However, the endpoint can be called per batch, which will return only the associates for the specified batch. However, calling the API per batch slows down the process. Is there a more efficient way to get the full information?

Good luck!!!d