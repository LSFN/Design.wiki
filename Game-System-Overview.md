The LSFN Game System is broken down into 4 main parts:
* [[The Environment (ENV)]]
* [[The Ship (SHIP)]]
* [[The Interface (INT)]]
* [[The Player]]

LSFN breaks from the traditional client-server model by introducing the user-client-server-server model. The Player is the user, the Interface is the client the user interacts with, the Ship is the local ship server, and the Environment is the remote (or possibly local) game server. They interface with one another in that sequence. These are explained more below.

From now on, these are referred to by their respective capitalised abbreviations to reduce confusion. These refer solely to _the software itself_ and not any in-game element.

# [[The Environment (ENV)]]

This can be considered to be very close to "the game server" in the traditional client game model. It holds the single source of truth for game state. It is responsible for the simulation of the game universe and everything in it. Many SHIPs connect to a single ENV. 

# [[The Ship (SHIP)]]

Each SHIP server is closely linked to the in-game concept of a ship. It acts mainly as a network hub, connecting as a client to a single ENV and also acting as a server to multiple INTs. INTs will subscribe to the SHIP for pieces of information about the ship's state and the SHIP will pipe this information out to all the subscribe INTs. The SHIP is not the storage location for the ship's state, that is stored on the ENV (because it is the single source of truth). Input comes from the INTs and is piped immediately to the ENV, output comes from the ENV and is piped immediately to subscribed INTs.

# [[The Interface (INT)]]

This is fairly close to the traditional game client. The players interact with this to get information about the game state and to effect actions within the game. The INT will be highly customisable and will be usable on a wide variety of devices so that players can configure their ship bridges however they like.

# [[The Player]]

The player is, perhaps obviously, not a piece of software and will not be developed by the developers (however, players may choose to develop themselves however they please). The player is however an integral part of the game because player to player interactions will be a large part of playing LSFN. A fair amount of the gameplay is therefore entirely removed from the game's software and beyond the control of the developers. That said, it is entirely possible to influence the actions of the players and guide them down certain paths.
 