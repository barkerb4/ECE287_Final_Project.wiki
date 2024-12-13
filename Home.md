# 2-D Platformer Video Game 
ECE 287 Final Project for Jamieson's Section C  
**Authors: Drew Zabkar ('27) & Ben Barker ('25)**  
## Project Description  
Our project attempts to implement a VGA output that displays a character that changes position through a Finite State Machine that implements a VGA Driver. The character must jump on platforms to reach the top and win the game. The project is not working in its current state. At this point we are unable to figure out how to properly use the VGA driver to change the position of our shape accurately. 

We were unable to create our original game design so we began a new project which still a 2D platformer game. The revised design involved a maze solving game where the player must navigate throughout the maze avoiding barrier and reach the end goal and to complete the game.
## Background Information
Initially, we wanted to recreate the game 2D platformer Donkey Kong. In a 2D platformer video game a player controls a character navigating a two dimensional environment. This typically involves moving right, left, up, or down. 

Since we could not get the Donkey Kong game to work. We decided to move on and create a maze solver game. You will still be using a two dimensional environment where you move left, right, up and down.

## Design 
Below is is chromatically listed the order that we created various parts of our projects. References are cited where applicable.  
### VGA Frame driver
We used a MATLAB image to .mif converter file to convert our initial game image to a .mif file. We then use the VGA Frame driver borrowed from Dr. Peter Jamieson's VGA examples in the files section on Canvas to display our image to the screen. This worked very well and we were able write the file to the screen accurately. Below is an image of a the first photo we were able to load to the project.  

![Image of our first write to screen](https://github.com/user-attachments/assets/7d5ad364-64fa-401b-a988-1288a8b59c01)


### gameDesign 
#### Donkey Kong  
Our gameDesign module was the next module we implemented. We coupled this module with an instance of the VGA Driver module in order to attempt to move the character in the bottom left corner. We implemented the use of KEY[1] as move right, KEY[2] as move left and KEY[3] as jump. 
![](image_2_snowflake_error.jpeg)
We ran into issues updating our character position to make it move right, left and up. When we pressed a key value we ran into various different errors. Below is what we called a "snowflake error" and the linked video is the snowflake error when the button is pressed.  

![image_2_snowflake_error](https://github.com/user-attachments/assets/6537eeb1-e8f2-45d3-a7f1-b10958b57a88)

Video of snowflake error:https://youtube.com/shorts/Mf3VEGRfhZM
  

We continued to debug the snowflake error and we were not able to fix the bug in our code. The first thing we tried to do was to increase the wait time in our code because we believed our code was running to fast and this caused our program to show the snowflake screen. This method did not solve our issue but instead caused a single pixel to move around our screen very quickly. You can see the video of the pixel moving quickly linked below. 

Video of pixel moving very quickly: https://youtube.com/shorts/T5bwsJBO7bI

After we tried to change the wait time and speed and it wasn't successful we tried to change our FSM and we could not complete the design. We talk ed with Peter Jamison and he pointed out our issue of trying to use the location from the mif file to update our screen. Instead we were supposed to use the memory instead the memory initialization file. We had discrepancies between these two things. After this we continued to debug and were not successful 

We spent roughly 15 hours attempting to debug these errors. We thought this could be because the write signal was remaining on. We turned this signal off throughout the entire module. This did not resolve the error. Since we were unable to fix this error we adjusted our gameDesgin code and began our maze solver design
#### Maze Solver
Our gameDesign module was the next module we implemented. We coupled this module with an instance of the VGA Driver module in order to attempt to move the character in the bottom left corner. We implemented the use of KEY[1] as move right, KEY[2] as move left and KEY[3] as jump. 

To move our character our idea was once one of the KEY values were hit we would update the idx_location value by NOT SURE -> “1’b1” and this would move our pixel the direction desired. Then once you exit the directional part of the FSM you enter the Clear part where the value for your last idx_location is changed to the background color black. Then our program would move to the next part of the FSM WRITE which should move the shape_location and then it would write a new pixel updating our pixel location on the VGA screen. You would repeat this process until you get to the goal area at the end of the maze. 

In our code we were able to move our pixel for the first cycle and then once we go to move for the second direction our file goes either into a full NOT FINISHED


## Results 
Write what we were able to complete
## Future Directions 
this is where we can write how someone could potentially fix our project 

testign change 




