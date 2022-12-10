The point of this wiki is to describe how to use this all so I won't get confused later. 
# Game Engine
The whole app is divided into 2 logical parts: Maribel, which is the core engine and Afterworlds, which is the actual game. The reason is that I'm not sure whether the core engine will work or not, so I have to keep them separate :)

**Maribel** contains all of the stuff needed for running the game, but does not include any actual content. Here's Server, Client, Events, ECS etc.

**Afterworlds** contains all of the contents, based on the Maribel architecture.

The main goal of Maribel part is to make it as flexible as possible in Afterworlds part to make content, what mainly means to avoid extra coupling, code redundancy and extra dependencies. For this purpose I implemented an ECS approach in the project, now objects never depend on each other. The main complication is to hook up the Server and Client parts with ECS, which will cause some difficulties because of entity reproduction on one side by another. This was accomplished by **Game Object** concept which serves as a descriptor class used to produce/reproduce an entity. 
* On **Client** entity can either be reproduced (received from **Server**) and produced (local entity that doesn't appear on **Server**).
* On **Server** entity can be produced and serialized to be dispatched to **Client**.

# General Architecture
As it was already said, the engine consists of 2 main parts: **Server** and **Client**. I had to split them due to further ability to implement multiplayer. Those two are logical.
But actually the engine consists of the following parts:
* Server - all stuff related to game updates
* Client - all stuff related to game representation for player, lets say.
* Common - all stuff required for both sides
* API - interaction with higher level contents, like **Afterworlds**.
* Utils - internal stuff, used inside the engine core.

**Server** and **Client** interact through the Bridges.
Bridge can be either **Local** or **Remote**.

**Local Bridge** - is for Singleplayer, no multiplayer can be performed, data is transmitted through shared memory.
**Remote Bridge** - is for Multiplayer, data is transmitted over UDP.

When the game starts, both sides initialize their bridges and start to share data: **Client** sends input data that is processed on Server, **Server** sends world updates which are used for rendering on Client.

### Technology Stack
* Java 11
* Maven
* JUnit 5 (testing)
* JSON build 20210307
* LWJGL 3.1
* OpenGL 4.3.0