# Dice Library 

Evolution

### Stage 1 - Pig
* Starting from functions only single die version of the dice game "pig"

### Stage 2 - Pig
* Added a prototypes for dice which will hold instances of die
* reduce/filter methods for sorting thru arrays inside
* way to add more dice
* Added a 2nd die to the game and used the prototypes to allow for as many dice as you want
  * _This does not have a js function to add the dice visually on the screen but they still are included in totals_

### Stage 3 - Design design fork
*  Turn based dice game don't need individual players so a scoreboard class is fastest way to develop
*  Non-turn based games or games with buttons to leave game before your turn need a way to identify which player is leaving thus a player ID paired to the score and a player class or object
*  Likely best to have a scoreboard holding an array of players which are player objects with id & score