**List here the aspects of the project that are dead ends, mistakes, and other things that should be pruned.**

**Make sure that you mention at least a single sentence talking about the state/reason for deletion.**

**Note that you shouldn't actually delete anything here yet, just having a list of artifacts is useful to understanding what is important and what is detritus.**

**If you have time, check with the project lead to see if you can use that time on these refactoring projects.**

# Apps
## Panel Registration
It seems like the entire Panel Registration App can be slated for removal. There is nothing that it does that isn't done in the Interview Board App. Unless we want some people to access the two tabs in Panel Registration without being able to access any of the other tabs in Interview Board?

Who though?

# Classes

# Objects
## `Primary_Tech__c Sub_Tech__c Stack_Tech__c`
Recommend that these 3 objects be slated for removal. Primary/Sub techs should just reference Stack__c objects instead. Any references to stack/tech picklists should be redirected to Stack__c object lookups. If this functionality of dependency is required between techs & stacks, we recommend having a self relationship (potentially via a junction object) between stacks.

# Fields

# Other
Workflows: 6 of the 5 workflows start "deactive." None of them matter (except for the MeetingCompleted Workflow)
