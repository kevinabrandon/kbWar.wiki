# kbWar Project Overview

This is a short overview for the kbWar project.

## Summary

## History

## Current Program

### Interactive play
The current program can play a game of war between 2 to 26 players.  
The user is able to shuffle the deck, deal the cards, and have the players throw down cards.  The program shows who wins each throw, and the cards that are won.  The program can also (auto-throw), throw down the cards quickly to speed up the game.

Here is a screenshot of the play in the middle of an 8-player game:

![kbWar 8-Player Game](http://i.imgur.com/Bbd44yP.png?1)

### Monte-Carlo Simulation
Besides showing the user single games, the program can run a monte-carlo simulation comupting thousands and even millions of games very quickly.  A summary of the games is then displayed.  The program can also output a *.csv file allowing the user to process the results of the simulation in another program (like Excel or Google Sheets).

Here is a screenshot of the program after a one million game simulation:
![kbWar 1,000,000 Games Output](http://i.imgur.com/jFPJ5iu.png)

And here is a probability distribution for the number of turns in a game computed by excel using the output file:
![The Probability Distribution for the Number of Turns in a Game of War (the card game)](http://i.imgur.com/GJrZyB0.png?1)
