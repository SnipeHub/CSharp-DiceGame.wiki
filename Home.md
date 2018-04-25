
# Master Plan

***


Welcome to the CSharp-DiceGame wiki!

Will be using this for brainstorming the issues and problems that will need to be solved.

# [] Dice Game Features []

## Project Farkle!
[Click for Game Rules!](https://www.pinterest.com.au/pin/417708934161245038/)
[More detailed rules](http://www.farkle.biz/)

* Will need arrays to store data, data of all dice, 12 in total, 6 for player one, and the other 6 for player 2. For now we will be focusing on only player 1.
* Random Number generator and an array to store values.
* Data will need to be stored for the dice the player decides to hold back, including up to 6 dice. 
* Give player option after first roll, once player chooses to hold back die, have option to collect what score you currently have and end turn, or collect current score and roll any remaining die
* If upon the player does hold back die, whichever die remain that a re-rolled, will be checked against a pre-defined dice score lookup table. If the die that generate does not result in any die having a score, then display on screen, you Bust!, end turn. clear current score and pass turn to player 2 or in this case pass turn. Need data store for current score 
* If upon a successful second roll, give player option to collect current points held back and end turn or hold back die and roll again. Go through score table check again
* The dice score assigned to the die that are held back, for example, if there are 3 number 1 dice held back, the score would tally 100pts for each die and displaying the total of 300pts. Defined score table array?
* Will need a total tally of successful dice points collected. Need data store of total score up to maximum 3000.
* Once score of 3000 is reached, end game, first one there wins.
* A counter to add all the score for you and be displayed on the screen.