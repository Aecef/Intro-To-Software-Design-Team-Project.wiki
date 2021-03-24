[Home](https://class-git.engineering.uiowa.edu/swd2020/team04_swd/-/wikis/home)
# Theater Fantasy Draft

## Problem Statement 
Your task will be to make a fantasy sport or fantasy TV application for any show or standard quarantine activity that you think could fill people’s needs for competition! Hopefully, this sparked some ideas as to what sport/show/activity you would like to design for and what features you would like to have in your program. Now we would like to offer some requirements to get you started and spark further innovation. Your project must include:
1.   Persistent Log: the backbone of your program will be a log of players/contestants/characters/etc. that each user will select from like any other fantasy app. This could take the form of a CSV/txt file, but we recommend implementing a SQL database.
2.   Draft: fantasy season must begin with a draft that allows users to fairly choose their teams for the upcoming season
3.   Trades: your users must be able to chat to negotiate deals and execute trades throughout the season
4.   Scoring: no fantasy season would be complete without a scoring system to update player/character stats and dole out points to the players in real-time as the database is updated

## Developer Documentation
The program consists of three main classes: `Draft`, `Player`, and `Server`. The Draft class contains all logic related to the drafting process. The Player class constructs the client-side GUI and all logic related to client-side functionality. The Server class constructs the server-side GUI and all logic related to server-side functionality. Client and server interactions are connected through the imported SockServer class.  

Two additional classes, `ClientTest` and `ServerTest`, simply serve as hosts for the client and server drivers, respectively.


**Log**
The `Actors.txt` text file holds actor information to be read from and used in the drafting process. This file will update its values based on previous drafts. This was done by dividing the lines of the .txt into two separate strings. These strings were then updated directly to the `ActorData` class. The point values can then be updated using the set methods within the ActorData class.

**Draft**
Is implemented by running through the array of `socketServer`. The order in which this is done is through an array. `draftOrder`, which is initialized within the method `startDraft` while also informing who starts the draft. I believe there is some small problem sometimes if player 1 begins the draft. After `doDraft` is used whenever a `Player` sends a message to check whether it is their turn or not within the `draftOrder`. If it is, then the player may choose one of the actors in the file if they have not been claimed; already claimed actors are not able to be picked. If the user enters an invalid name, then they will be notified and the server will keep waiting until a correct value is submitted. Also, if it isn't the player's turn they will be told it isn't their turn yet. The draft continues for 5 rounds. Once the draft is completed, the draft will not be able to be called again, since there is only one draft per season.

**Trade**
Trade is implemented by various validations of `roster` to verify that the actors are indeed in that client's roster and thus can be traded by that client. Messages regarding the trade are performed by `sockSever[i].sendMessage(String)` where i is the message to be sent to that client. If a trade is to be accepted, a special message must be sent and this message is identified by `processConnection()`, which then tells the original `sockServer` that the trade is to be excepted and this executes the `executeTrade()` method. The `executeTrade()` performs the swapping of actors in the roster.  The utility function `isActorInPossesion` determines whether that actor is in the client's roster.

**Scoring**
Within the Server class, the method updatePoints will simulate your drafted actors' performances with a randomizer to determine what they did that week to earn points. The method will not run unless the draft has ended, nullifying the '$update' command until the draft ends. There are 10 weeks per-theater season for this draft simulation and as such, the method is encompassed by a for loop that will continue for 10 iterations, each iteration being a new week. Every week, every actor drafted by each client is going to earn points by doing something. They might get signed for a commercial, voice acting role, television series, or movie. Whatever happens to the actor is completely random. The points earned are updated within the specified ActorData, simultaneously updating the file.

UML Diagram: ![uml diagram](https://class-git.engineering.uiowa.edu/swd2020/team04_swd/raw/master/TheaterFantasyDraft/doc/Diagram/UML.png)

## User Documentation
To run this program, the user cannot simply run the 'ClientTest' class. First, as this assignment requires a networking component, the user must first run the 'ServerTest' class before running ClientTest. The client can only connect to the server if it is running. Otherwise, there will be an error running the program. To add additional clients, simply click the green run button again in the upper-right corner of IntelliJ. If the green run button is no longer there, make sure to follow these instructions:
Run -> Edit Configurations -> Check the 'Allow parallel run' checkbox

After the system has been correctly created, the user will be met with an interface welcoming them to the Theater Fantasy Draft! There is a list of commands that the user can type into the input text field at the bottom of the client. The actor information is ordered in the format of name, points from the previous season, and which player owns them. The number in the third space should be 0 at the beginning of every draft since no player has drafted them. Type the '$draft' command in the input text field to begin the draft, which will include all of the players connected at the time. Once it is your turn to draft an actor, type their name in the text input field and hit ENTER. Once the draft has ended, type the '$update' command in the input text field. This will begin the acting season, separated by weeks. Every week, you will gain points according to how well your actors perform. If you would like to see how they perform against other drafted actors, typing the '$totalroster' command will display their performance against the other players' actors.

## JavaDocs
The java documents are served from a local web server on this machine. To start the webserver, navigate to the directory immediately above where the source code is checked out (i.e. \~/git ) and then use "python -m SimpleHTTPServer" in that directory.

```shell
cd ~/git
python -m SimpleHTTPServer&
```

Note: if you are running Python 3 (which you can check via opening a terminal and typing: python --version), then the command is:

```shell
python3 -m HTTP.server
```
[Click Here to View JavaDocs](http://localhost:8000/team04_swd/TheaterFantasyDraft/doc/package-summary.html)

## Source Code
[Click Here to View Source Code](https://class-git.engineering.uiowa.edu/swd2020/team04_swd/tree/master/TheaterFantasyDraft/src)

