_Process of hooking in new object is causing discovery_

Scoreboard is basically the display object - shouldn't be the god object
- shows scores of players ... likely should call to each `player in players` for the scores
- roundScore ... all changes to it, (reset, add or subtract should be held in it)
- activeplayer ... we use css dots currently ... like need to move dots from here ... also track who is active in control
- game state ... playing or not belongs
- win conditions ... has it's own features and manipulations but is sub of scoreboard?
- players ... is it's own thing ... id, name & score - need to show

Dice are their own thing
- dice class holds individual die
- die class is sides & other attributes
- hook for reroll or yagni? like yagni currently