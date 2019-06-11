# Welcome to the Level2_CatchAnAlien wiki!

## Problem or Task

You are required to create a simple dodge type game for a class of seven year olds to play. The game should be animated where the player can move an object left or right to avoid other objects moving straight down the game area. In this example the object being moved is a spaceship and it is dodging planets. Points are gained for each planet successfully dodged. A life is lost if a planet collides with the spaceship.

## Specifications:
* On starting the player should be given the game’s instructions.
* Each player enters their name. 
* The player should then be asked how many lives they want. (This should be a number between 1 and 5 inclusive). 
* Introduce levels of difficulty as the player’s score gets higher. (This could be speeding up the planets or slowing down the spaceship’s movement).

**1.	Investigate and understand the problem:  What is required?**

identify classes required, inputs, outputs, what variables (and their datatypes) are required and what processing the program might have to do.

_Inputs:_ Player’s name, number of lives, mouse click to start and stop game, pressing left arrow and right arrow keys to move spaceship left and right

_Outputs_: Display Player’s name, score, number of lives. Planets moving down, spaceship moving left and right.

_Variables:_ score as integer, lives as integer, spaceship as Bitmap, area as rectangle

_Processing:_ program needs to move the planets down the game area (pnlGame). The program needs to check for collisions between the planets and the spaceship, whether the planets have reached the bottom of the game area. Then update the score and lives as appropriate. If a certain score is reached the planets’ speed will be increased. Another timer will be used to animate the spaceship moving. The program needs to scan for a KeyDown event to see whether the left and right arrows are down to move the spaceship. (We will also have a KeyUp event to check when a key is released. This enables smooth movement using the arrow keys.)

**2.	Design a Solution – How we’re going to solve the problem**

First we will write a general algorithm for the game. Then we will break it down into chunks of code.
 

Possible Algorithm of the solution (Pseudo-code)  

_Display the initial screen._    
_Declare the variables to be used._    
_Display instructions_    
_get a valid player name_    
_get a valid number of lives_    
_When the user clicks ‘Start’, enable timers to start the game._    
_Repeat_    
    _Move planets down the screen_   
    _Move the player’s spaceship left or right in response to the arrow keys_    
    _If a planet reaches the bottom of the screen then_    
         _Place planet at top of the screen_    
         _Increase score by 1_    
         _Display the score_      
     _If a planet hits the player’s spaceship then_    
            _Decrease lives by 1_    
	    _Display the score._    

_Until user clicks the ‘Quit’ button or game is over._    

Here is a draft of the GUI (Graphical User Interface) i.e. the form.
![design](https://github.com/martinburchnz/Level2_CatchAnAlien/commit/d069add96f68d9cc94fc37212221e2d12cc35b76#diff-0a861a31ca6d7dac4510962b47ff25df)


