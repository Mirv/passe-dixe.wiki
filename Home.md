# Dice Library 

Evolution

### Stage 1 - Pig - **Done**
* Starting from functions only single die version of the dice game "pig"

### Stage 2 - Pig - **Done**
* Added a prototypes for dice which will hold instances of die
* reduce/filter methods for sorting thru arrays inside
* way to add more dice
* Added a 2nd die to the game and used the prototypes to allow for as many dice as you want
  * _This does not have a js function to add the dice visually on the screen but they still are included in totals_

### Stage 3 - Pig, but for passe-dixe - Design fork - **Done**
* Turn based dice game doesn't need individual players so a scoreboard class is fastest way to develop
* Non-turn based games or games with buttons to leave game before your turn need a way to identify which player is leaving thus a player ID paired to the score and a player class or object
* Likely best to have a scoreboard holding an array of players which are player objects with id & score
* Classes & subclasses: Scoreboard<WinCondition, Players<Player, TheDice<TheDie

### Stage 4 - Pig still, but clean up of concerns - passe-dixe 
* Visualization, like dom handling should be separated from non-component type objects
* A game rules class to run flow, call to components & dom objects

### Stage 5 - Implement passe-dixe
* Rules object
  * how to roll
  * how to win
  * pay in logic
  * pay out logic
* scoreboard needs re-arrangement to allow players to dynamically be added in via button
* dice need resizing to allow tons more to be added dynamically via button