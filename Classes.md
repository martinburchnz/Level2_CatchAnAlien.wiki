Now we have a better understanding of the problem, what classes and objects do we need and how will they interact with each other through their methods to solve the problem?

We are looking to move an object, an alien, around the game area. This suggests that we need an **Alien class**.

What do we need in this class?
What fields?
We want to use an image of an alien and draw it on the game area. To do this we need to place the alien image in a rectangle.     
The **fields** so far are:    
alien :Image    
alienRec: rectangle    
x: int   y: int 	width:int	 height: int     
We also need a score, add 1 when user clicks on the alien    
score:int    
also we need a variable that is a member of the Random class so we can move the alien at a random speed.    
rand : Random    
and    
xspeed, yspeed: int;   to set the speed of the alien    

What **Methods**?    
We need to draw the alien on the game area and we need to move it around.    
So our methods are:    
drawAlien, moveAlien and Alien(the Constructor to initialize our fields).    

We need a timer to move the alien randomly around the game panel and call the paint event (to draw the alien on the game panel)    
A timer to count down.    
A Paint event to draw the alien in the panel.    
A Mouse down event (if the mouse is clicked on the alien add one to the score)    
A Menu strip for starting: set score to 0, enable the timers to start the game and exiting the game.   



