### Link User to Players

* Triggered By:
> * Associate Player with User - Process



* LeaderboardAllTime Component Bundle:
> * leaderBoardAllTime.js
> * leaderBoardAllTime.html
> * leaderBoardAllTime.css



* leaderBoardAllTime.js:
> * connectedCallback() is a call to an apex class method (getPlayersSortedByAllTimeScore), which will return a query result that represents the top x amount of players
> * connectedCallback() also defines a function (displayPlayers(players)), which provides the list of players to be displayed to the view

* leaderBoardAllTime.html : 
> * Employs SLDS for styling
> * Loops through the provided list and displays the player name and player score

* leaderBoardAllTime.css : 
> * Aligns the player name text to the left and the player score text to the right
> * The h1 styling is configured so that it will be displayed in an even 1/3 column fashion (as can be seen on the registration page of quiz app)