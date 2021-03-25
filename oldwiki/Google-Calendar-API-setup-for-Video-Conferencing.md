(WIP)

### In order to implement the Google Meets video conferencing tied to the meeting object, API calls need to be made to the Google Calendar API. There is a tutorial linked in the next section that was used as a guide for initial setup and as a guide for creating the steps that follow. 

***

Here is a link to a tutorial that was originally used for setup:
[Tutorial](https://salesforceprofs.com/salesforce-to-google-rest-api-integration/)

***

### 1. Create App in Google Console
* Go to Google Cloud Platform and Log in with a Google account to hold all of the events.
* Select Create button to create a new Project (App)
* Select Project Name and click Create button.
* Select ENABLED APIS AND SERVICES
* Choose the needed API (Google Calendar API)
* Go to OAuth consent screen. Add Application Name, add Application Logo (optional Interview Board Logo) and what is a very important select scope. Scope defined what type of access your app can guarantee.
* Create credentials, choose for that OAuth client ID.
* Credentials are needed to connect our Google project with Salesforce.
* Select Web Application, add some Name, leave other fields blank. We don’t know Authorized redirect URLs yet.
* If everything goes good you should receive a client ID and client secret.

### 2. Configure Salesforce Auth. Provider
* In Salesforce go to Setup > Auth. Provider > New and select Open ID Connect
* Select Name, paste Consumer Key and Consumer Secret. You can find it in Credentials > OAuth 2.0 client IDs.
* Add endpoints:
> Authorize Endpoint URL: https://accounts.google.com/o/oauth2/v2/auth

> Token Endpoint URL: https://oauth2.googleapis.com/token

> Necessary google endpoints you can find [here](https://developers.google.com/identity/protocols/oauth2/web-server).
* As a default Scope use scopes defined in your google app. e.g emails.
* After saving you can find Callback URL in Salesforce Configuration section. Copy the link and paste it in your credentials (Credentials > OAuth 2.0 client IDs).
> Must be done for each org that will be doing callouts!

> Remember: “Domain must be added to the authorized domains list before submitting.“
* Test your connection. Open Test-Only Initialization URL and OAuth-Only Initialization URL.

### 3. Create Named Credentials in Salesforce
* In Salesforce go to Setup > Named Credentials > New Named Credentials
* Select:

– Name

– URL – https://www.googleapis.com

– Identity Type – Named Principal 

– Authentication Provider – Auth. Provider defined in the previous step.

– Scope – Space-separated scopes defined in your google app. 

– Start Authentication Flow on Save – Check it to authorize to your google account.

* Authorize to your google account. 
> IMPORTANT! We need to open an unsafe connection.
* Allow for access. 
* If everything is ok, you should be authorized as a user.
* If you find ” The authentication provider didn’t provide a refresh token. If the access token expires, your org won’t be able to access this named credential. ” that means you don’t have refresh token logic. 
” TIP You can add query string parameters to the base URL, if necessary. For example, to get a refresh token from Google for offline access, use https://accounts.google.com/o/oauth2/auth?access_type=offline&approval_prompt=force. You need the approval_prompt parameter to ask the user to accept the refresh action so that Google continues to provide refresh tokens after the first one. “

> IMPORTANT! Go back to Auth. Provider and replace old Authorize Endpoint URL with a new one:
https://accounts.google.com/o/oauth2/auth?access_type=offline&approval_prompt=force
* Check the connection once again. You should be able to see Authorized.

### 4. Remote Site Settings
* To make callouts we need to add our endpoint to Remote Site Settings in Salesforce.

* Go to Setup > Remote Site Settings > New Remote Site
* Fulfill fields, as Remote Site URL use: https://www.googleapis.com

### Congrats! You should be able to make callouts now.
* For making callouts, the calendar ID should match the email for the Google account. 
* If you are having trouble, refer to the tutorial linked at the top of the page. It has images that follow these steps that are very useful.

