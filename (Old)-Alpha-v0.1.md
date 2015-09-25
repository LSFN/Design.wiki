=Features= 
These are the features that the first alpha will have

==Environment (ENV)== 
* Arbitrary numbers of SHIPs
** SHIPs may connect and disconnect as they please
*** This should not crash the server
*** A SHIP may not necessarily inform ENV of their disconnection
* SHIPs move on a 2D plane within a given area
** Receive movement info from ship: this will be acceleration values in the two axes, each can be either -1, 0 or 1
** Ships stop when they reach edge of area
* Send the ships' locations to all SHIPs

==Ship (SHIP)== 
* Can connect and disconnect to a given ENV
** Connection info shall be passed by an INT
* Arbitrary numbers of INTs
** INTs may connect and disconnect as they please
*** This should not crash the server
*** An INT may not necessarily inform SHIP of their disconnection
* INTs are subscribed to outputs
** Was it called the subscribable register model?
** Currently, this will be just be this SHIP's acceleration control values and this ship's location
** All INTs will subscribe to the same values
* INTs will also be sent other ship-locations but these won't be subscribed to
** this is because the other ships' locations are not part of this ship's available information
* INTs can update controls
** Currently just the afore mentioned acceleration values
** Controls will not be subscribed to at this stage
*** all INTs may use the controls
*** we need to consider whether controls need subscribing to for later

==Interface (INT)== 
* Can connect to a specified SHIP
* Can tell a connected SHIP which ENV to connect to
** Can tell the SHIP to disconnect from the ENV
* Will subscribe to the
* Can control the ship through some rudimentary controls
** These
* Displays the location of the ships (as a dot because that's what the "ships" are at the moment)
** on a 2D top down view of the game area
* Can disconnect from the SHIP

==Graphics== 
We likely need to have a discussion with everyone involved about whether we use someone else's graphics engine, or try to roll our own. Is that part of this milestone, or for a future one? If it's for the future, we should note here that the graphics code made at this stage will be throwaway (which is fine IMO).

At the moment we should have a very simple 2D display of a dot showing the ship's position. No graphics engine should be needed for this, I'm talking about a swing canvas and some buttons.

=Protocol= 
see [[Alpha v0.1 protocol]]