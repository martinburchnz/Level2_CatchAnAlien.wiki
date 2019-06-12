# Welcome to the Level2_CatchAnAlien wiki!

## Problem or Task

‘Catch An Alien !’ will be a game in which a player has a set amount of time to click on or try to catch an ‘Alien’ which is moving rapidly around the screen. Points will be awarded for each successful click on the ‘Alien. Players will try to gain as many points as they can as the available time counts down to zero.

**1.	Investigate and understand the problem:  What is required?**

identify inputs; outputs, what variables (and their datatypes) are required and what processing the program might have to do.

_Inputs_: Mouse click to start and stop game. Mouse click on the alien to score points. 
_Outputs_: Display score, time left. Alien moving around the game area.

_Variables_: An alien image, datatype Image; alienRec, datatype Rectangle (to put the alien image in); score, datatype integer;

_Processing_: program needs to use a timer to animate the alien i.e. move it randomly around the game area (pnlGame). The program needs to check whether the alien has been clicked. If so, update the score. Another timer will be used to count down the time left. 



**2.	Design a Solution – How we’re going to solve the problem**

First we will write a general algorithm for the game. Then we will break it down into chunks of code.
 

Possible Algorithm of the solution (Pseudo-code)  

_Display the initial screen._    
_Declare the variables to be used._    
_When the user clicks ‘Start’, enable timers_    
_Repeat_    
    ```_Move ‘alien’ around the playing area._        
    _If user clicks on ‘alien’ then_    
        _Increase score by 1._    
        _Decrease time by 1._```   
_Until user clicks the ‘Quit’ button or timeleft = 0._        
_If timeleft = 0 then_    
    _Display final score._    
    _End_

Here is a draft of the GUI (Graphical User Interface) i.e. the form.

![Sketch of game interface](https://github.com/martinburchnz/Level2_CatchAnAlien/blob/master/CatchAnAlienDesign.png)
