# Tic Tac Toe Game for Lego Mindstorm

## Requirements

* Eclipse
* EV3 Plugin
* EV3 Roboter
* Lego Mindstorm EV3 ColorSensor


***


## Init Classes

### LogicConsole

Main Class, where the logic of the game loaded in console.
This calls the function **startGame()** and return the **main menu** to console.

### LogicRoboter

This class is supposed to do the same as **LogicConsole**, but return the display to the EV3 Modular.
Menu control is fully per Modular.

### Logic

Class Logic trigger the main method, which calls the function startGame() in LogicRoboter.


***

## Boardgame Classes

### Field

Field class defines the value of each box in the field. This class has a function called **isFree()** that checks if the value in the chosen field free or occupied.

### Board

Board class has a function that draws the board game. This class calls the field value from **field class** and print each value to the display.

### Round

This class determines the logic of each round. For example, it defines the player turn, counts the moves and asks for a next round.

### Match

Match class sets a match for the game. There are options like **Player vs Player**, **Player vs Computer** and **Computer vs Computer**. This class also sets the score for each round.

***

## Player Classes

### Human

Human-type of player. This class has a function of player move.

### Computer

Computer-type of player. This class has a function of computer move and difficulty algorithm.