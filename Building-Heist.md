_The plan is to write about the core elements of the application. I want developers to be able to navigate the project and know where to change stuff, if they want to customize the app for themselves._

_This project is a standalone product. It's not meant to be an API or framework. Instead, it's a working example of a "simple" multi-player game for Unity3D with a functional game server. This is for developers interested in seeing the source of a working real time multi-player game. Lots of problems are solved and I plan to write about the fun (sticky) ones. Some problems are not solved or could be solved better, and I will write about those too._

# Game Server Overview
 
Persistence Design
 - Relational database for relational data and credential storage
 - Object Store for large objects (game states)
 - Shared Cache for active data 
 
Core Library
 - Defines game objects, game rules, and game workflows
 - Server Interfaces , defines how server will work and how persistence models will work
 - transport objects used for server responses and actions
 - ** needs to support .NET 3.5 for Unity3D
 
Providers Library
 - Default implementations of the server interfaces. This is where 3rd party libraries are used. 
 - this is where data access is implemented via Entity Framework, MongoDB Driver, ServiceStack Redis Client
 
Web Server
 - Uses MVC Controllers and SignalR Hubs to expose functionality of the Core server interfaces
 - "Wires Up" which actual providers are used for the Service implementations
 - Manages authentication ( super basic, just for sample )
 - Synchronizes Active Cache data back to object store.


# Game Overview

Dependencies
 - Newtonsoft.JSON
 - SignalR Client (independent port for 3.5 compatability)
 - Hamburglar.Core ( by me! mentioned above as "Core Library" )


## Multiplayer Networking
 
The game uses service calls extensively. Service calls come in two category: HTTP GETs, and WebSocket messages ( via SignalR ).

HTTP is used for things like : authentication, creating games, creating accounts and getting available games for player.
WebSockets are used for in game actions and communications within an active game. Player actions send messages that update the other player's games. Actions like : Joining a game, Entering rooms, Entering floors, getting loot  and leaving traps.
 
A number of problems arise in real time communication. For example, responses don't always come in a predictable order. For that reason, each game client keeps track of "data version" at a few levels of granularity, and communicates "current version" with most messages to inform the server of how out of date it might be, and the server will provide the appropriate data to catch that client up. 



## Procedural Content

When I think of video games, I think of running through a level with various challenges. The level is usually created by artists and required a lot of people and effort to fine tune the level to make sure it's cool. That's most games we know and love. The problem with that is once you play the level 500 times, it gets old. A strategy to maximize replay-ability of a game is to have levels and challenges create themselves dynamically.

Minecraft does this. Lots of games actually do this. For Building Heist, the building floors and rooms are created dynamically when you run the game. This allows me to have buildings and rooms that look different. 

The **BuildingManager** class in the game project builds and arranges rooms dynamically. I used a combination of randoms, with configurable bias, and some fun math to fit furniture nicely in rooms with random sizes. 


## Custom App UI Framework

I created the **Weenus UI** framework to support ScreenManagement, Back Navigation, Page Transitions and Databinding. I plan to break this out into it's own repo soon, but it's not ready for that yet. Building Heist makes use of this framework for Log In Form, Create User Form, Games List (databound from web service), App Menu and overlays. The Weenus UI framework also supports StyleSheets to centralize color decisions across the app. 



![title screen](https://s3.amazonaws.com/GiveUpGamesPublic/heist/heist02.png)
![game screen](https://s3.amazonaws.com/GiveUpGamesPublic/heist/heist01.png)
![game screen](https://s3.amazonaws.com/GiveUpGamesPublic/heist/heist03.png)
![game screen](https://s3.amazonaws.com/GiveUpGamesPublic/heist/heist04.png)


### Download the latest stable release of the Game (windows)
https://s3.amazonaws.com/GiveUpGamesPublic/heist/building-heist-win.zip
_This is the game ONLY. Not the server. This release of the game points to my hosted server that runs the game. You are free to play around on it. You can create an account. No email required._