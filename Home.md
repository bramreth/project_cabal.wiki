#project-cabal wiki

for initial information please view the [README file](https://github.com/bramreth/project-cabal/blob/master/README.md) this 
contains all primary information about project planning and will be updated with project changes and what the current focus of development is.

##Game rules: 

###Deck construction:
- A deck contains a 20 card stockpile and a 20 card deck.
- There can be no more than 4 copies of a card in a deck.
- There are 2 types of card, citizens and plots.
- Citizens have a name, cost, effect/passive effect/none and power.
- Plots have a name cost and effect.

###turns:
There are 5 phases for each players turn: stockpile, draw, play, combat and end
- **Stockpile:** the player may put the top card of their stockpile into play
- **Draw:** the player may put the top card of their deck into their hand
- **combat:** citizens may deal damage to one target equal to the creatures power (unless there is a building in the way? tba) any damage destroys a creature, and damage to a player is dealt in the form of putting that many cards from the top of the players stockpile into their discard pile
- **play:** costs for citizens may be payed and then that card may be put into play
- **end:** the turn is passed to the opponent for them to  begin their phases.

##card types:

###Citizens:
- have a cost to pay, in order to play the citizen during the play step
- may have a passive effect, a play effect or none.
- have a power, which is how much damage the creature can deal to a player
- have a piece of art depicting the citizen. The citizens effect and power must represent their theme/design

###Plots:
- have a cost to pay in order to play the plot during any step
- have an effect that is resolved ones the plot is played
- have a piece of art depicting the plot. this must reflect the theme of the card

##UML diagrams: 
[initial class diagrams](https://github.com/bramreth/project-cabal/blob/master/Class_Diagram.PNG)

##Further concepts:
resource tax, taking damage for having too many cards in hand/no maximum hand size.

a static handler for playing games would be necessary, that could hold copies of the decks and manipulate them, i.e. have a discard pile, shuffle etc without affecting the original deck.
