# Overview

## Architecture
![Global architecture](https://github.com/SmallProdGame/UnityNetworking/blob/master/Wiki/global-architecture.png)

This image shows you the architecture of a game which uses this networking solution.

You can see the same schema two times, this is just to show that you can have different stacks for each regions. In most case, you will just need one stack. The second thing we can see is that there are two game servers for each matchmaking server, again this is not an obligation, this is just to scale your stack as your game grows.

For tests and for simple games, you just need one matchmaking server connected to one game server.

![Script architecture](https://github.com/SmallProdGame/UnityNetworking/blob/master/Wiki/script-architecture.png)

This other image shows you the different communication scripts you can use in our solution. This architecture assumes that you use our package [SmallProdGame Matchmaking](https://github.com/SmallProdGame/NetworkingMMNode) for your matchmaking solution.

## Matchmaking server
The matchmaking server is the first link between the players and the game server. The player will first join a game or create a game through the matchmaking server which will communicate to the game server to give it the information.

The matchmaking server is independent from our solution which means you can create your own. However, we recommend you to use our solution made in NodeJS which is available [here](https://github.com/SmallProdGame/NetworkingMMNode). This solution is totally customizable and should perfectly fit with all kind of games.

## Game server
The game server is a version of your game, built as a server from Unity. That means it will not render the game, it's a more lightweight version of the game which should be run on a server.

In fact, you will make your game in Unity and when you are ready to build it, you will have to build it twice. One time for your players and another time for the server.

***


With all those informations you are now ready to start making your multiplayer game!