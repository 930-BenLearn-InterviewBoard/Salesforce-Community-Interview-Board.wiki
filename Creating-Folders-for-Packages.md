We are creating different folders in VS code. Why? For two reasons:

1. Humans can parse the classes easier.
2. Future teams can then create packages (unlocked packages).

For example, we are putting the metadata and classes needed for the quiz in a folder called "quiz," and keeping metadata and classes that are required by multiple apps in the "force-app\main".

In order to create different folders in the VS code (to get the quiz folder to populate) you have to add the folder to the sfdx-project.json. This can be found near the bottom of the VS code file (below the README.md). This json contains the package directories.

It should say:

	{
	  "packageDirectories": [
	    {
	      "path": "force-app",
	      "default": true
	    }
	  ]
	  "namespace": "",
	  "sfdcLoginUrl": "https://login.salesforce.com",
	  "sourceApiVersion": "48.0"
	}

We need to add another "path," and while we can make it the default, we maybe shouldn't (unless we want to).

add inside the square brackets:

	{
	  "path": "quiz",
	  "default": false
	}

These folders **will not exist on the Org**, so it technically does nothing (other than the two benefits mentioned at the top of the page).

Be careful, when you create a new class in the developer console, it will put it into the 'force-app/main/default/classes' folder. So if it is important to keep classes in the right folder, make sure to either move the folder after creating it in the dev console, _or just create the class in VS Code._

For more information, research Unlocked Packages:
[https://developer.salesforce.com/docs/metadata-coverage/51](https://developer.salesforce.com/docs/metadata-coverage/51)
