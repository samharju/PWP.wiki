# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: 
This API can be used to play a multiplayer game of gomoku using different clients.  
Client can:   
* Create a game,  
* join a game,  
* Post a move,  
* get the state of the game  
* see leaderboards  
Gomoku is a simple and fun way to kill time and creating a cross platform client agnostic platform is a handy way to organize multiplayer games. 

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2:  
This api perimits user play gomoku game.
User will register on site. User will see a list of other active users, User can see the leaderboard from previous games. User can play either alone against computer or with other player. In 2 player mode players meet each other in the lobby and are assigned to the same game. During play the user sees the gameboard where all already played paws are visible. When on their own turn the player can place a new pawn. Players will be notified when it is his/her turn and when the game ends. Also win or lose of game will be notified. When game ends and result will stored on leaderboard. User can delete current game and remove their user name.


![diagram](uploads/dl1_sketch.png)

## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2:  
This api could be used to play gomoku from practically any device capable for an internet connection: From a mobile client written for smartphones, a commandline interface via text commands, in a web interface or even a dedicated gomoku client you can install on a computer.
Since it is a game all the clients would provide roughly the same functionality as far as the api is concerned but each one could be implemented on the front end however the developer likes. a command line interface could for example draw the gameboard with ascii art while a full fledged mobile app could display a slightly more userfriendly interface that has icons for example. Perhaps the icons could even be stored in the database itself.



## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---
---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

### http://kevinalbs.com/connect4/back-end/info.html
* RPC

Explanation form linked page:
* One functional endpoint, all can be used as either GET or POST requests.

* **/getMoves** - Main Checking
* Parameters
  * board_data: A single string containing 49 characters
  * player (optional): Which player (1 or 2) to find moves for.
* Returns a JSON object. It contains the column of the move mapping to it's relative min-max score

* **/hasWon** - Checks if a board is a winning board for a player. Only checks for a single piece.
* Pameters
  * board_data (same as above) 
  * player (optional) Which player (1 or 2) to find moves for..
  * i The ith row (with 0 being top and 6 being bottom) of the piece to check
  * j The jth column (with 0 being left and 6 being right) of the piece to check


### https://github.com/cralcubo/tic-tac-toe-rest  
This tic tac toe rest api provides similar functionality as what we are desinging. It is a CRUD REST.
All the regular HTTP-methods are supported and they function as one would generally expect:
* POST - create new resource
* PUT - modify the state of existing resource instance
* GET - retrieve existing resource instance
* DELETE - remove resource instance


##### GET /rest/games[?expand=true]

Returns a list of games, with expand the json format will be expanded to include details.

##### GET /rest/games/{id}

Get an existing game.

##### POST /rest/games

Create new game.

##### PUT /rest/games/{id} --data "{status:"aStatus"}"

Change game status, valid choices: STARTED/FINISHED.

##### DELETE /rest/games/{id}

Remove game instance.

##### GET /rest/players

Get list of all players.

##### GET /rest/players/{playerId}

Get details of a player.

##### POST /rest/players/{playerId}/{aCoordinate}

Make a move in a game that player is active in.
 
## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Overview| Sami Harju| 1h| 
|Related work| Sami Harju | 1h| 
|Main concepts and relations| Teemu Hannula | 1h| 
|Related work| Teemu Hannula | 1h| 
|Overview| Tuukka Veteli | 40 min|
|API uses| Tuukka Veteli | 1h|
|||| 
