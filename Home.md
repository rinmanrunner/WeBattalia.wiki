Welcome to the WeBattalia wiki!

# Goal 
Design a web version of the board game Battalia in Java.
Needs to support multiplayer and multiple games at once 
Possible AI in the future. 

## Board
Board - This represents the playing board. It contains Spaces, and keeps track of connections between those spaces created by roads. It also tracks cities and a player’s influence area, which is the entire area that connects to their cities. In Battalia, the Board is 7x7 for a 3 or four player game (with some spaces being impassable in 3 player), and 5x5 for a two player game.

### Board
Properties:
NxM Space array
emptySpace (nxm bool array)
cityOwner (nxm bool array)
cityLevel (nxm bool array)
upDownConnection ((n+1)xm array)
leftRightConnection (nx(m+1) array)
playerInfluence(nxmxp array)
Methods:
highlightSpace(n,m)
showLegalBuildSpace(Player, Road)
updatePlayerInfluence(Player)
misc setters and getters

## Space
Space - Each space on the board is represented by an object. Spaces can contain a Card (specifically Road or City) and Heroes. The property isImpassable is true when a space is unable to be built in because it has no connections. 

### Space
Properties:
	card Road (City is a type of Road)
	heroes (1xn Hero)
	isImpassable boolean
Methods:
	Setters and getters for card, heroes, and isImpassable