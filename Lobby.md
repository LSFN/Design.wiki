Before a game can begin, the SHIPs that will be in the game must connect to the lobby. New connections from unseen SHIPs are only permitted in this state. The connecting SHIP provides its version and the name of the ship represented by this SHIP. If the SHIP has connected to this ENV before, it can provide a SHIPID and GameID indicating that it is reconnecting rather than joining anew; this is used to reconnect SHIPs in-game.

The ENV responds to this join request by sending a response message. The response contains the ENV's version and indicates if the attempt to join the lobby was successful, giving an error code if it wasn't. The join is unsuccessful if:
* There is a mismatch in the versions of the ENV and SHIP.
* The game is already in progress and the SHIP wasn't in the lobby when the game started.
* There is a SHIP already connected bearing the same ship name as the one provided by the connecting SHIP.
If the join is successful, the response will also contain a SHIPID and GameID. The SHIPID identifies the SHIP to the ENV and the GameID is the reference for the current game to be played / being played. These are both UUID v4 strings.
