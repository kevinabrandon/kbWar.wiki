# kbWar Project Overview

This is a short overview for the kbWar project.

## Summary
The kbWar program is an interactive simulation of the [card game War](https://en.wikipedia.org/wiki/War_(card_game)).  It allows the user to play with up to 26 players.  You can play the game one turn at a time, or have it run quickly to see how the cards fall.  Alternatively you can run thousands or even millions of games and see a summary of them all.

## Background

After playing the simple card game with my 7-year-old daughter, I had several questions. Questions like, how long does a typical game last? How often do you get a WAR (tie)? How often do you get a double WAR? Can you ever have an unending game? I decided to write a program to find answers to these questions.

Also, I’ve never used GitHub before, but I’ve heard this is the place to host your code, so I thought I might as well try it out.

## Current Program

### Interactive play
The current program can play a game of war between 2 to 26 players.  
The user is able to shuffle the deck, deal the cards, and have the players throw down cards.  The program shows who wins each throw, and the cards that are won.  The program can also automatically throw down the cards quickly to speed up the game.

Here is a screenshot of the play in the middle of an 8-player game:

![kbWar 8-Player Game](http://i.imgur.com/Bbd44yP.png?1)

### Monte-Carlo Simulation
Besides interacting with individual games, the user can run a monte-carlo simulation, computing thousands and even millions of games very quickly.  A summary of the games is then displayed.  The program can also output a *.csv file allowing the user to process the results of the simulation in another program (like Excel or Google Sheets).

Here is a screenshot of the program after a one million game simulation:

![kbWar 1,000,000 Games Output](http://i.imgur.com/jFPJ5iu.png)

Using the output file created by this program we were able to compute this probability distribution for the number of turns in a game using Excel:

![The Probability Distribution for the Number of Turns in a Game of War (the card game)](http://i.imgur.com/GJrZyB0.png?1)