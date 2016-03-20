Welcome to the WeBattalia wiki!

# Goal 
Design a web version of the board game Battalia in Java.
Needs to support multiplayer and multiple games at once 
Possible AI in the future. 

## Board
Board - This represents the playing board. It contains Spaces, and keeps track of connections between those spaces created by roads. It also tracks cities and a player’s influence area, which is the entire area that connects to their cities. In Battalia, the Board is 7x7 for a 3 or four player game (with some spaces being impassable in 3 player), and 5x5 for a two player game.

### Board Object Description
###### Properties:
* NxM Space array
* emptySpace (nxm bool array)
* cityOwner (nxm bool array)
* cityLevel (nxm bool array)
* upDownConnection ((n+1)xmx2 array)
* leftRightConnection (nx(m+1)x2 array)
* playerInfluence(nxmxp array)

###### Methods:
* highlightSpace(n,m)
* showLegalBuildSpace(Player, Road)
* updatePlayerInfluence(Player)
* misc setters and getters

####### Notes
The connection matrices have two layers. The first layer is true if a road connection exists or is allowed along a particular connection. The second layer is true if a connection is blocked or is allowed to be blocked. So, it is possible for both arrays to be true if both spaces adjacent to that space are empty. 
## Space 
Space - Each space on the board is represented by an object. Spaces can contain a Card (specifically Road or City) and Heroes. The property isImpassable is true when a space is unable to be built in because it has no connections. 

### Space Object Description
###### Properties:
* card Road (City is a type of Road)
* heroes (1xn Hero)
* isImpassable boolean

###### Methods:
* Setters and getters for card, heroes, and isImpassable

## Card
Card is an abstract class containing color, cost, and type. It is the superclass for Road and Unit 
### Card Object Description
###### Properties:
* color enum
* cost  nx1 int/enum
* type int/enum
* isHighlighted bool

### Road subclass
###### Properties:
* connections 1x4 bool (Up, Right, Down, Left)

###### Methods
* rotate(direction int) (1 for CW, -1 for CCW, 2 for 180)

#### Special subclasses of Road
##### StraightRoad 
* cost=[1S,1F]
* connections = [1 0 1 0]

##### CurveRoad 
* cost=[1S,1F]
* connections = [1 1 0 0]

##### ThreeRoad 
* cost=[1S,2F]
* connections = [1 1 1 0]

##### CrossRoad 
* cost=[1S,2F]
* connections = [1 1 1 1]

#### City - a subclass of Road
###### Properties:
* cost=3 Frimen, 3 Chiefs, 3 Priests, or 3 Lords 
* level int
* owner int (player number, zero for neutral)

##### Special subclasses of City
###### EndCity 
* connections = [1 0 0 0]

###### StraightCity 
* connections = [1 0 1 0]

###### CurveCity
* connections = [1 1 0 0]

###### ThreeCity 
* connections = [1 1 1 0]

###### CrossCity
* connections = [1 1 1 1]

### Unit - a subclass of Card
###### Properties:
* strength int

#### Special subclasses of Unit
##### Supply
* cost=NaN (comes with Frimen, Chief, Priest, or Lord)
* strength=0
* Used to retreat

##### Frimen 
* cost=2 Supply
* strength=1

##### Chief 
* cost=3 Supply
* strength=2

##### Priest
* cost=4 Supply
* strength=3

##### Lord
* cost=5 Supply
* strength=4

##### Artefact - a subclass of Unit
###### Properties:
isDouble boolean
##### Special subclasses of Artefact
###### Tool 
* cost=3 Frimen
* strength=0
* Worth 2 Frimen

###### Weapon 
* cost=2 Frimen & 1 Chief
* strength=1
* Starts Battles

###### Amulet 
* cost=2 Frimen & 1 Priest
* strength=0
* Modifies other cards randomly

###### Title 
* cost=2 Frimen & 1 Lord
* strength=0
* Upgrades rank of card

###### Scroll 
* cost=1 Frimen & 1 Chief & 1 Priest
* strength=0
* Changes Color

###### Tent 
* cost=1 Supply & 1 Frimen & 1Chief
* strength=0
* Can hold other units for future turns

###### Horse 
* cost=2 Supply & 1 Chief
* strength = 1
* Can move heroes up to 3
* Used to retreat

##### Great Artefacts - subclass of Unit
TBD

## Hero
Heroes are summoned with a weapon and two supply. They roam the board and allow players to attack cities. They can also attack other heroes. 

### Hero Object Description
###### Properties:
* color enum
* gender string
* cost = 2 Supply and 1 Weapon
* location (1x2 int representing the location on the board)

## Deck
A deck contains 1 or more cards. It can be shuffled, deal its top X cards, find a card by color, or add a card(s). It also has a property to be faceup. Most decks in this game with be faceup, the exception being the Nation deck for each player
###### Properties
* cards - nx1 array of Card
* faceUp - bool to indicate whether deck is faceup (true) or facedown

###### Methods
* shuffle() - randomly sort the deck
* nx1 Card = deal(int n) - returns the top n cards of the top as an array of Card. Removes these Cards from the array of cards held by the Deck
* Card card = dealCardByColor(string color) - search the deck for the card of the specified color and remove it. This is used when a player gets to specify a card of a certain color for an artefact, uses a scroll, or uses a title. The deck is automatically shuffled after the card is removed. 
* addCard(nx1 Card card, string action) - add a card to the Deck. Use string "action" to specify 'top','bottom', or 'shuffle' to add cards to the top of the deck (as you would a shelter), bottom (when you upgrade with title), or shuffle the cards after adding (as with a scroll)

## Assets
The assets object handles the interaction between the object that a player owns. A hand contains multiple Card objects, usually 6. The Assets object determines whether you have a cohort (3 or more cards of the same color). It also has methods to play cards into an ActionLine object, play cards into Ambush, Mulligan (discard your hand of six and draw 5), and takes care of drawing your hand from your Nation Deck, discarding to your shelter, and reshuffling your shelter into your Nation deck when necessary.
###### Properties
* hand - nx1 array of Card
* cohortBonus - int 
* canMulligan - boolean (indicates whether player can mulligan)
* nation - Deck with cards from which to draw
* shelter - Deck with cards that have been discarded
* ambush - 3x1 array of Card
* actionLine - ActionLine for the hand 

###### Methods
* findCohortBonus() - Determines cohort bonus from color of cards 
* recallFromAmbush(nx1 Ambush) - recall cards from the players Ambush
* ambush(int intoAmbush, int intoLimbo) - remove card o.hand(intoLimbo) from the game to put card o.hand(intoAmbush) into o.ambush
* play(nx1 int num) - put o.hand(num) into o.actionLine end remove them from hand
* return() - return the last card from actionLine to your hand
* mulligan(Deck nation) - discard hand of 6 cards and replace with top 5 cards from Nation deck. Can only be called if canMulligan is true.
* draw(Deck nation, int num) - Draw "num" cards from the top of your Nation deck. If Nation deck is depleted, this method will automatically reshuffle the players shelter
* discard(Deck shelter) - discard all remaining cards to the shelter

## ActionLine
The action line object contains one or more cards. Its responsibility is to determine what cards can be purchased or what actions can be performed based on its contents. It is a child of the Assets object and can accept cards from Assets.hand. It also accepts cards from other decks when purchasing, for example, a unit to finish out the ActionLine. The ActionLine sends its cards to Assets.shelter when it is done. 