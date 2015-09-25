=Common to all= 
* Python console
* Encapsulated networking
** All network functions are interacted with solely through a single network interface (different on each program).
** Implements liveness testing: this checks if clients have silently disconnected and handles such disconnects properly.

==Python console== 
This will be used for interaction with the programs' administrative functions. This will manifest on the command line interfaces of each program.
===RCon=== 
RCon is a function of the python console. Basically, it executes a command on the server that was issued on the client as if it were typed in to the server's console. This will be facilitated by the protocol.

==Encapsulated networking== 
This is a simplification of the networking that abstracts all the complicated nitty-gritty bit fiddling and most (if not all) of the exception handling. This implements liveness testing, disconnect handling and message parsing.

==Interface== 
The interface will now show a 3rd person view of the ship. The ship is to be represented as a sphere. At the moment, the only other things in space are other ships and they can only be seen through the ship's radar, therefore the other ships will be represented as 'blinking glowy point radar contacts' and not like the ship.

----
=INT= 
* Will subscribe to SHIP inputs and outputs.
* Will implement some basic controls for ship movement.
* Will display some view of the 3D world.

==Controls== 
The controls are to interact with the ship's thrusters. These should be keyboard controls.

==3D world view== 
This will display a 3rd person perspective of the ship and the space beyond. Other ships will only be observable through the sensor data and so they should be represented as some sort of glowy point in space (not a sphere like the ship).
----
=SHIP= 
* Can send ready-up signals to ENV.
* Can rejoin ENV if disconnected during a game.
* Simulates space local to the ship.
** All things inside the ship
** Probably a small volume around the ship
** Will be simulated relative to the ship
** Will simulate some ship systems
*** An engine.
*** A sensor.
* Will subscribe to ENV inputs / outputs.

==Lobby== 
When the SHIP first joins the ENV, the ENV will inform the SHIP as to whether it is in game or not. When it is not, it is in the lobby. The SHIP will subscribe to the SHIP client list and will be able to send a "ready-up" packet. The ENV will start the game via another packet.

==Rejoining== 
The SHIP may become disconnected during the game. If this happens it can reconnect by providing the ENV with it's session token when it joins (this token is provided by the ENV when the game starts). The ENV must then provide all the necessary admin info to the SHIP and the SHIP subscribes to all the necessary / desired information. If the SHIP disconnects during the lobby phase, it will be removed from the SHIP client list and it will have to reconnect fresh (in any case, no session key has been provided by this point and the ENV would ignore one if it was given one).

==Simulation== 
The SHIP will still be acting as a relay at this stage. Things will eventually be simulated on the SHIP when we have some ship internals we want to simulate. For now though it should accept INT subscriptions and fulfil them with data received from it's own subscriptions to ENV.

----
=ENV= 
* Runs a SHIP lobby
** SHIPs will connect to this before starting the game.
** The only functionality of the lobby is a ready-up system
*** Once all SHIPs are ready, the game will start.
** Once the game is started, connections from other SHIPs will be refused.
*** However, rejoining will be fully supported.
* Simulates a universe
** Externally observable aspects of the ships
*** Mass
*** Rotation
*** Position
*** Velocity
*** Acceleration
** Ships will now be spheres instead of points

==Lobby== 
See "Lobby" under the SHIP section.

==Simulation== 
This will use the chosen physics engine. The simulation will simulate the so called "external properties" of ships (which are currently spheres). Exactly what these are is to be defined more rigorously, these do include Mass, Rotation (pointless for spheres?), Position, Velocity and Acceleration. To simplify things for the moment, the physics objects can only utilise 2 dimensions (i.e. locked to a horizontal plane and cannot pitch / roll). This will tie in with the creation of the simulated ship object.

=Protocol= 
See [[Alpha v0.2 protocol]]