**UNFINISHED, UNUSED BUT STILL USEFUL ATTEMPT AT CREATING A MULTIPLAYER(WITH SINGLE PLAYER OPTION), MULTI SESSION GAME**

## TL;DR:
Aura components weren't able to get the socket up and running. So we decided to get the sockets running inside a LWC, and put the LWC inside the Aura component. The Aura component already has a way of rendering information. All that needs to be done is set up the socket, send out an emission upon user submit (by pressing the ENTER key), and rerender the UI of the other users who are listening and handling for emissions.
This was built out with a messaging component, but you can easily translate it into a answer-choosing game.

**NOTE**: This method is best for building out a quiz app game from **scratch** . If you want to use the existing quiz app game for multi sessions, we have left behind some recommendations [here](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Creating-multi-session,-multiplayer-games-with-existing-Quiz-App-game).

## The Plan

The requested application calls for 

1)Single player use.
Solution: Give the user the ability to choose 
whether to hop on a server or to play a game that
does not require a server. This can be done by creating a game "session" (record) in the backend with the time and date it was created, and updating the answers of the user to that record. If the user has not completed all questions of the current game,we can give the user the ability to continue unfinished "sessions" in the case of internet outages/reloads. 

2)Multiplayer and Multi-session games.
Solution: Create multiple servers to host the different sessions. NOTE: You will only have as many
sessions as you have hosted servers. Also, you would
have to identify the state of the server i.e. whether users can join or whether the game has started.

3)Real-time updates
The game will be hosted on a community page; Community users do not have access to PushTopic objects, rendering Streaming API useless. 
Solution: Utilize web sockets. 

## The attempted implementation
We attempted to implement the following:
https://blog.jamigibbs.com/websockets-in-salesforce-with-lightning-web-components/

utilizing the aura framework. We built a very simple chat component with "Post" object, only to realize that the sockets cannot be used within aura due to CSP limitations. We were forced to (attempt to) learn Lightning Web Components in a few days, so that we can use it to follow the blog step-by-step. 
However, due to time restraints and lack of LWC experience, we weren't able to configure the sockets with our setup. 
The code provided has what we beleive to be a socket connection open upon the rendering of the Lwc. All that would be needed is to create an emission upon sending a message, and a reciver for emissions. 
Upon receiving the emission, the component would re render with the new information from the back end.
Note: There is no actual data being passed through the websocket, rather it is merely notifying a users UI that new information exists in the backend, and to retrieve it.

## What does this chat component have to do with the game?
Initially, we thought implementing a simplified version of the blog's instructions would take less than a day; we wanted to understand the functionality of this application before we attempted to integrate it with the existing quiz app. 

We would now strongly advise against attempting to implement this functionality in the existing quiz app. The current quiz app was built to emulate Kahoot, so there is no real UI on the community page itself; on the user side, all of the UI happens on Heroku. This makes for two issues:
1) A game will alwas require a manager/host/someone with access to the Salesforce org to start the game, thereby not allowing users to spin up a Heroku dyno/access the server/"start the game", and
2) Single player mode is not achievable with this model.

Instead, we believe that in light of these drawbacks, creating a game from scratch would be an acceptable alternative. You can modify the "Post__c" object to hold a chosen answer instead of a text field, and base the game around that functionality; listening for a new answer and updating the UI when an emission is recieved. You can create an apex class that uses the timestamp of the submitted answer and the answer chosen, giving the front end data for displaying a leaderboard. You can then relate answers from different users to a specific game through a junction object (a session perhaps), which would then allow you to have the state of the current game, which could then be used to allow or block a user from joining a game or starting a new one. 

## The code
The code does not exist anywhere in this repo. This is because we wanted to create the chat app outside of it and integrate the functionalities into the quiz app game once we understood how it worked. 
If you would like to follow that approach, simply create a custom object named "Post" with a a text area field called "body". Both will automatically be appended with '__c' to denote that they are custom a custom object or field, respectively.

Here is the code:

**chat.cmp **


    <aura:component controller="chatController">
    <aura:attribute type="String" name="userInput" default="" />
    <aura:attribute type="List" name="allPosts" />
    <aura:attribute type="Boolean" name="allPostsCalled" default="false"/>
    <aura:handler name="init" value="{!this}" action="{!c.doInit}"/>
    
    <aura:if isTrue="{!v.allPostsCalled}">
        <aura:iteration items="{!v.allPosts}" var="post">
            <h1>{!post.Owner.Name}: {!post.body__c} </h1>
        </aura:iteration>
    </aura:if>
    
    <lightning:input value="{!v.userInput}">
    </lightning:input>   
    
    <lightning:button name="Enter" label="Enter" onclick="{!c.submit}" />
    </aura:component>

**chatController.js**

({
    submit : function(component, event, helper) {
        let userInput = component.get("v.userInput");
        let action = component.get("{!c.createPost}");
        component.set("v.userInput", "");
        action.setParams({
            "body":userInput
        });
        
        action.setCallback(this, function(response){
            let list = response.getReturnValue();
            helper.pageRefresh(component);
        });
        
        $A.enqueueAction(action); 
        
    },
    
    doInit : function(component, event, helper){
        helper.pageRefresh(component); 
    }
})

**chatHelper.js**

({
	pageRefresh : function(component) {
		let getAction = component.get("{!c.getPosts}")
        	getAction.setCallback(this, function(response){
            console.log("loop??");
            let list = response.getReturnValue();
            component.set("v.allPosts", list);
            component.set("v.allPostsCalled", true);
            
                                  
        });
        $A.enqueueAction(getAction);}
})


Here's the apex controller that the chat.cmp component calls.

**chatController.apxc**

public class chatController {
	@AuraEnabled
    public static List<Post__C> getPosts(){
		List<Post__c> allPosts = [SELECT Owner.name, body__c FROM Post__c];
        return allPosts;
    }
    
    @AuraEnabled
    public static Post__c createPost(String body){
        id userID = UserInfo.getUserId();
        Post__c newPost = new Post__c();
        newPost.OwnerId = userID;
        newPost.body__c = (body);
	 	insert newPost;
        return newPost;
    }
    
}

As you can see, it's a very simple version of what's in the blog post. The websockets come into play in the Lightning Web Component, which 
can be found here:

https://github.com/alex-png/chatSocket_lwc.git

The code is commented, but all we really did was follow the instructions on the blog. (Note: you will need to upload what and how the blog tells you to in order to call them in the LWC.)

We ran into an error that didn't allow for the socket to initialize, (event is deprecated) but otherwise this is the logic we took from the blog. LWC cannot hold an aura component, but an aura component can hold a LWC. So all that needs to be done is get the socket working and stick it in the Aura chat component, and you should be set to go.

## What if I don't want to use this method for creating multiple sessions? 
If you want to use the existing quiz app game for multi sessions, we have left behind some reccomendations [here](https://github.com/revaturelabs/Salesforce-Community-Interview-Board/wiki/Creating-multi-session,-multiplayer-games-with-existing-Quiz-App-game).