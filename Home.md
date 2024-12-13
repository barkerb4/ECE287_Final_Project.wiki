# 2-D Platformer Video Game 
ECE 287 Final Project for Jamieson's Section C  
**Authors: Drew Zabkar ('27) & Ben Barker ('25)**  
## Project Description  
Our project attempts to implement a VGA output that dynamically displays a character, with its position controlled by a Finite State Machine driving the VGA interface. The character is meant to navigate a maze to win the game.  

## Background Information
We were inspired by the 2D platformer Donkey Kong. In a 2D platformer, a player controls a character navigating a two-dimensional environment. This typically involves moving right, left, up, or down. We opted for a game where a 1-pixel character would navigate a maze. The project is not working in its current state.  

## Design 
Below is is chromatically listed the order that we created various parts of our projects. References are cited where applicable.  
### VGA Frame driver
We used a MATLAB image to .mif converter file to convert our initial game image to a .mif file. We then use the VGA Frame driver borrowed from Dr. Peter Jamieson's VGA examples in the files section on Canvas to display our initial image to the screen. Below is one of the images we wrote to the screen. 
  
![initial_display](https://github.com/user-attachments/assets/d3023127-63e8-47bd-b7e0-bcf235d842f9)

### Game Module  
We used gameModule to implement the movement of the character. This module implements a Finite State machine to update the character's position. The idea here was to change the color of the original position of the character to the background color. Increment the character position, and then update the pixel of the new character position to the color of the character. This section of our project is not currently working. Below is an image of what happens when we attempt to move the character. We called this image a "snowflake error".   
 
 
![image_2_snowflake_error](https://github.com/user-attachments/assets/6537eeb1-e8f2-45d3-a7f1-b10958b57a88)

Video of snowflake error:https://youtube.com/shorts/Mf3VEGRfhZM
  

We continued to debug the snowflake error and we were not able to fix the bug in our code. The first thing we tried to do was to increase the wait time in our code because we believed our code was running to fast and this caused our program to show the snowflake screen. This method did not solve our issue but instead caused a single pixel to move around our screen very quickly. You can see the video of the pixel moving quickly linked below. 

Video of pixel moving very quickly: https://youtube.com/shorts/T5bwsJBO7bI

After we tried to change the wait time and speed and it wasn't successful we tried to change our FSM and we could not complete the design. We talk ed with Peter Jamison and he pointed out our issue of trying to use the location from the mif file to update our screen. Instead we were supposed to use the memory instead the memory initialization file. We had discrepancies between these two things. After this we continued to debug and were not successful 

We spent roughly 15 hours attempting to debug these errors. We thought this could be because the write signal was remaining on. We turned this signal off throughout the entire module. This did not resolve the error. Since we were unable to fix this error we adjusted our gameDesgin code and began our maze solver design
#### Maze Solver
Our gameDesign module was the next module we implemented. We coupled this module with an instance of the VGA Driver module in order to attempt to move the character in the bottom left corner. We implemented the use of KEY[1] as move right, KEY[2] as move left and KEY[3] as jump. 

To move our character our idea was once one of the KEY values were hit we would update the idx_location value by NOT SURE -> “1’b1” and this would move our pixel the direction desired. Then once you exit the directional part of the FSM you enter the Clear part where the value for your last idx_location is changed to the background color black. Then our program would move to the next part of the FSM WRITE which should move the shape_location and then it would write a new pixel updating our pixel location on the VGA screen. You would repeat this process until you get to the goal area at the end of the maze. 

In our code we were able to move our pixel for the first cycle and then once we go to move for the second direction our file goes either into a full white screen or a snowflake screen. We ran out of time in our design so this project is not complete and needs further work.
Video of maze attempt : https://youtu.be/1HNXlrGg1xA 
## Results 

## Potential Solution
The primary issue with the maze was that the pixel movement did not function as intended. A potential solution would be to continue debugging the idx_location variable and carefully examine its boundaries to ensure there are no invalid memory updates causing the error. This approach could help pinpoint and resolve the underlying issue.






