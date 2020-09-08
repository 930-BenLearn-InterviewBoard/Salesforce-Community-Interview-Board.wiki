
## Installation

### Requirements

The quiz requires two applications: a host app and a player app.

The host app is a Lightning Web Component (LWC) app running on a Salesforce org.

The player app is a mobile app built with Lightning Web Component Open Source (LWC OSS). It runs on Node.js deployed on Heroku.
You'll need a free [Heroku account](https://signup.heroku.com) to set it up. A free account lets you run the game with a small group of players. If you run the game with a larger group, consider upgrading to a [Hobby Dyno](https://www.heroku.com/dynos).

### Step 1: Host App Installation

There are two installation options for the host app:

#### Option 1: Managed Package (recommended)

If installing on a Developer Edition org, you first need to set up **My Domain** by following [these instructions](https://help.salesforce.com/articleView?id=environment_hub_get_started_my_domain.htm&type=5) and keeping the default login policy.

1. Click [this link](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t0N000001BlHuQAK) to install the host app package and choose **Install for All Users**.

    You'll need to approve access to `https://chart.googleapis.com`. We use this library to draw leaderboards.

1. Set up permissions:
    1. Navigate to **Setup > Users > Permission Sets**, click **Quiz Host**
    1. Click **Manage Assignments**
    1. Click **Add Assignment**
    1. Check your user and click **Assign**.
1. Navigate to **Setup > Integrations > Change Data Capture**, enable Change Data Capture for the **Quiz Player** object and **Save**.

#### Option 2: Scratch Org (for development purposes)

We assume that you have a working Salesforce DX environment (Salesforce CLI installed, Dev Hub configured and authorized). See this [Trailhead project](https://trailhead.salesforce.com/en/content/learn/modules/sfdx_app_dev/sfdx_app_dev_setup_dx) for guided steps.

1. Open a Terminal and clone the git repository:

    ```
    git clone https://github.com/fostive/quiz-host-app.git
    cd quiz-host-app
    ```

1. Run the installation script. The script deploys the quiz host app on a scratch org with a `quiz` alias and pre-loads `sample` questions.

    MacOS or Linux

    ```
    ./install-dev.sh quiz sample
    ```

    Windows

    ```
    install-dev.bat quiz sample
    ```

    Once the script completes, it will open your new scratch org in a browser tab. If you close the tab or get disconnected, run this command to reopen the org `sfdx force:org:open -u quiz`

### Step 2: Player App Installation

1. Generate a [security token](https://help.salesforce.com/articleView?id=user_security_token.htm) for your Salesforce user.
1. Generate a secure password using [this service](https://passwordsgenerator.net/) or any other. This will be the secret **Quiz API Key** that you'll set later in both applications.
1. Deploy the **Quiz Player App** to Heroku by clicking this button:
   <a target="_blank" href="https://heroku.com/deploy?template=https://github.com/revaturelabs/Salesforce-Community-Heroku/edit/master" title="Deploy to Heroku">
   <img src="https://www.herokucdn.com/deploy/button.svg" alt="Deploy to Heroku"/>
   </a>

1. Set the <b>Config Vars</b> for the Heroku Player app as following:

    | Variable                | Description                                                                                                                                                                     |
    | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | `QUIZ_API_KEY`          | The Quiz API key.                                                                                                                                                               |
    | `SF_LOGIN_URL`          | The login URL of your Salesforce org:<br>`https://test.salesforce.com/` for scratch orgs and sandboxes<br/>`https://login.salesforce.com/` for Developer Edition and production |
    | `SF_PASSWORD`           | Your Salesforce user's password.                                                                                                                                                |
    | `SF_TOKEN`              | Your Salesforce user's security token.                                                                                                                                          |
    | `SF_USERNAME`           | Your Salesforce username.                                                                                                                                                       |
    | `COLLECT_PLAYER_EMAILS` | Whether the app should collect player emails (true/false).                                                                                                                      |

### Step 3: Host App Configuration

1. In your Salesforce org, go to **Setup > Remote Site Settings** and add a new site named `Quiz_Player_App` with the player app URL.
1. Generate a minified URL for the Heroku player app using [this service](https://bit.do/) or any other URL shortener (opt for a custom link for greater readability).
1. Go to **Setup > Custom Metadata Types** and click **Manage Records** next to **Quiz Settings**.
1. Click **New** and add a record with these values:

    | Field                     | Description                                               |
    | ------------------------- | --------------------------------------------------------- |
    | `Player App URL`          | The Heroku player app URL.                                |
    | `Player App URL Minified` | The minified URL for the player app.                      |
    | `Quiz API Key`            | The password that was generated earlier.                  |
    | `Question Timer`          | The duration of the question timer (default: 12 seconds). |

1. Using the App Switcher, navigate to the **Quiz** Lightning app. If the installation went well, the quiz page should appear with no errors:


At this point you can:

-   [test the game](#playing) with the sample question.
-   [set up extra questions](#step-4-questions-setup)

### Step 4: Questions Setup

Questions are stored as **Quiz Question** records.

The **Quiz Session** record controls the list of selected questions and specifies the questions' order. Use the component on this record page to rearrange questions (don't forget to save your changes).

You org should have one and only one **Quiz Session** record at any time.

Make sure to edit the **Quiz Session** record after adding new questions as they aren't automatically added to the quiz.

#### Option 1: Importing questions using the Data Import Wizard (Recommended)

You can create or import questions by adding records manually or by importing them in a CSV or XLS file with the [Data Import Wizard](https://help.salesforce.com/apex/HTViewHelpDoc?id=data_import_wizard.htm).

Use this table template to save time:

| Label     | Answer A | Answer B | Answer C | Answer D | Correct Answer |
| --------- | -------- | -------- | -------- | -------- | -------------- |
| 1 + 1 = ? | 1        | 2        | 3        | 4        | B              |

#### Option 2: Importing questions using the Salesforce CLI

You can import questions with the Salesforce CLI.

1. Get a zip with custom questions and extract in the `data` folder. Assuming that your custom question folder is named `CUSTOM_QUESTIONS`, you should have the following files and folders:

    ```
    /data
    /CUSTOM_QUESTIONS
        /plan.json
        /sfqz__Quiz_Question__cs.json
        /sfqz__Quiz_Session__cs.json
        /sfqz__Quiz_Session_Question__cs.json
    ```

1. Run this script to remove existing questions:

    ```
    sfdx force:apex:execute -f bin/wipe-data.apex
    ```

1. Run this script from the project root to import your custom questions:

    ```
    sfdx force:data:tree:import -p data/CUSTOM_QUESTIONS/plan.json
    ```

## Troubleshooting

Review these common problems. If you can't find a solution to your problem, [open a new issue](https://github.com/fostive/quiz-host-app/issues).

**Player app is not starting (Heroku error page is displayed)**

-   Check the Heroku app logs for the cause of the error. The app will refuse to start if your Salesforce credentials are incorrect (most likely error).
-   Verify your Salesforce credentials in the configuration variables of your Heroku app.

**Player app is not updating when switching game phase (from registration to question for example)**

-   Check that you have registered the correct Remote Site in your org.
-   Check that your Quiz API Key is correctly set up in both the Custom Metadata Types and in the configuration variables of your Heroku app.

**Player app is slow/lags, questions do not show up on time**

See the [Performance and Scalability](#performance-and-scalability) section.

**Something is wrong with the quiz data or you'd like to reset it**

-   Reset the game using the Reset button on the quiz app. This resets the quiz session to the registration phase, clears players and previous answers.
-   Run the following script wipe ALL quiz data. You'll have to reimport questions.
    ```
    sfdx force:apex:execute -f bin/wipe-data.apex
    ```

**You're seeing a "Failed to validate Quiz app settings: Read timed out" error on the host app**

Refresh the page to fix the problem. Refer to the **Player app wake-up** section of this document for more information.

## Performance and Scalability

Performance is critical to the game experience: it must be as close as possible to real-time.

In full transparency, we have no precise benchmark on how well the game scales and which kind of Dyno to use but here are some pointers:

-   A free Heroku Dyno supports a 50 player game just fine.
-   The app has worked flawlessly with 400 players on a Heroku Performance dyno but we never tested with more.

All the pressure lies on the Heroku infrastructure and in particular on the Node.js WebSocket server. We cannot guarantee how the network (sockets and load balancer) behave at large scale.

Note that Heroku datacenters are only available in North America and Europe. If you are running the quiz from another region (i.e.: India, Australia...), there's a chance that players will experience some lag.


## NOTE
Most of this setup information was provided from this repo: 
https://github.com/fostive/quiz-host-app

We modified the setup information to meet our specific implementation, but if you would like to dive deeper in to the planning and documentation behind this project, please refer to the original repo.

https://github.com/fostive/quiz-host-app
