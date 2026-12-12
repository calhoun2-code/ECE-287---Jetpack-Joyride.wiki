# Background Information

For ECE 287, we chose to recreate a similar game to the game "Jetpack Joyride." In the original game, it continues endlessly until you die, and you can collect power-ups throughout the game and gain different vehicles/jetpacks by collecting coins. However, for time and complexity reasons, we have decided to not include any power-ups or changes to the jetpack/vehicle, and instead repurposed what the coins do in our game.

# Design
The goal of our game is to reach the ending of the game, which is to escape the lab and reach the rocket, all while avoiding losing all three lives and collecting as much coins as you can, which speeds up the game depending on the amount of coins you have collected. This game consists of multiple Verilog files (i.e., game_control.v, coin_counter.v, hearts_lives.v, obstalce_draw.v, etc.) which are then instantiated into the top module, vga_driver_to_frame_buf.v. 

### Game's VGA
The size of the game is 640 x 480 pixels, and to create the scrolling background of the game, we drew the different backgrounds on Piskel with the dimensions 160 x 120 pixels and we just scaled it up by four within our top module. We reduced the size of the background image and up scale it in the top module to reduce memory storage and reduce compile time.
To create the scrolling effect of our game, we created a 10-bit register, called offset_px, which tracks how far the background has scrolled horizontally, and set a parameter for the background to move at a set speed of 3 pixels per frame (parameter [9:0] SPEED_PX_PER_FRAME = 10'd3;). We split the background images into tiles stored in the ROM, and instead of physically reading each image at a time, we use the positive frame tick/clock and the frame speed to instead change which pixels of the memory file of the backgrounds are being read.

Backgrounds:
* Normal underground laboratory: First image and tile in the ROM
* Aquarium Wall inside laboratory: Second image and tile in the ROM
* Lava Cave inside laboratory Third image and tile in the ROM
* Outside Rocket (ending): This background/tile is only implemented and added to the rotation of the scrolling VGA when it satisfies the condition of rocket request == 1'b1, if not, this background is ignored and the VGA continues to use the three other backgrounds to create the continuous game effect.

### Controls
Our game is controlled using the buttons and switches on the FPGA board. We will only be using the FPGA for the movement of the character(up, right and left) and the distance traveled (pixels...) on the seven-segment display. There is no down movement in the game; that is a set parameter/constraint of the game where you fall "naturally" due to gravity.
* Move up: KEY[0]
* Move right: KEY[2]
* Move left: KEY[3]
* Reset: SW[0]

### Features
* _Hearts_: There are three hearts/lives located within the top left corner of the screen, and when the character collides with an obstacle, you lose a heart. After a one-second delay, the game resumes again. If you lose all three lives, the game over screen pops up, and the game is over. To create this as code, we saved the hearts into a 2 bit register (output reg [1:0] hearts;) and for the delay, we implemented it within our game_control.v file, which controls any/all game logistics (i.e., player movement, obstacle movement, gravity, etc.) and set the delay as a parameter to be called on when the right conditions are met (parameter RESTART_DELAY = 28'd50000000;). Heart sprites have the dimensions of 16 x 16 pixels.

***To create the random "spawning" of the coins and obstacles, we use LSFRs to randomize the order in which the coin patterns and obstacles will appear, and for loops to state which Y-coordinate they will appear at and the formation of it.***

* _Coins_: To create the randomized coin patterns and spawning pattern, we used a mix of for loops, LSFR's and always blocks. Below are the different types of coin formations which can "spawn" within the game. Along with the obstacles, we use a for loop (i.e., for (i = 0; i < 100; i = i + 1)), which will go through the different formations at least once each before repeating in a different randomized order. 
However, to create these coin formations, we first define the white block which will be our individual coins, and create this image by color matching the color to each individual pixel, and any unused pixels of the white block turn "transparent" (aka, we define within our code that any unused pixels used for the coin colors, just display the background VGA color instead, creating the "transparent" effect). Then, we defined a bigger white block of which could fit 100 coin transformations inside, and we used the same concepts we used for the individual coin color implementation. 
  * Heart
  * Square
  * Star
  * Phrase: "ECE 287"
* _Obstacles_: To create the randomized spawning pattern of the obstacles, we used a mix of for loops, LSFR's and always blocks. The for loop we used looked like this, for (i = 0; i < 4; i = i + 1), which shows that it will each go through each variety of obstacle once before repeating the patten or random appearing obstacles. We determine when another obstacle can be randomized and shown by using a countdown register which will set a specific time/pixels moved before another obstacle appears (spawn_timer <= spawn_timer - 10'd1;). 
  * Lasers: Some design, multiple variations of lasers (vary by color), and have dimensions of 30 x 90 pixels.
  * Rockets: Along with the variety of lasers, rockets are "spawned" in at random, and have dimensions of 40 x 24 pixels.

* _Game-Over Screen_: Once you lose all your lives, a game over screen pops up with a small red border around the outside edge of the game. We created this in our game by using an if statement to check how many hearts we have left (if hearts != 0, continue after a delay; else, end and show the game over screen along with a red border).
* _Success Screen_: Once the player collides with the rocket at the end of the game, a you win screen pops up with a small green border around the outside edge of the game. We created this in our game by using conditional statements to only show the success screen pop-up and green border when all these conditions are true: the player still has a heart/life left, the distance traveled is greater than or equal to 8,0000, and the player collides with the pixels of the rocket. If even one of these conditions isn't met, the ending and success screen won't show up.

# Results & Conclusions
This document provides a basic overview of the elements and features of the game, Jetpack Joyride, and some more in-depth details about how we implemented and coded some of the more challenging parts of our game. It also provides any sources/inspiration we got and used while making our project. To sum up our project, we made an alternate version of the original game, Jetpack Joyride, which contains an ending after travelling a certain distance and replaces the option of power-ups and the change of jetpack with the speed boost of collecting a certain number of coins. If this project were to have been started a little bit earlier, we hopefully would've been able to implement power-ups and creating a closer match to the original game.

# Videos & Demos

All images implemented in the game are provided in the folder labeled 'images' in the code tab of GitHub. The images of the backgrounds used in the VGA are given in order to help develop the understanding of how we coded our VGA.

Background #1 of "scrolling" background: Consisting of these two images that are put together and considered "Background #1

<img width="160" height="120" alt="lab w_door background" src="https://github.com/user-attachments/assets/4529d75b-10da-4044-874b-cb365c2660ee" />
<img width="160" height="120" alt="lab w_no door background" src="https://github.com/user-attachments/assets/3974e6ba-ece8-4562-9841-16cab584c4f1" />

Background #1 of "scrolling" background: Consisting of these two images that are put together and considered "Background #2

<img width="160" height="120" alt="fish w_shark background" src="https://github.com/user-attachments/assets/71cbc7f2-e874-40a5-b236-fb70b3d6e169" />
<img width="160" height="120" alt="fish w_turtle background" src="https://github.com/user-attachments/assets/32ba039c-4e75-443f-9512-0bdde10c99ef" />

Background #1 of "scrolling" background: Consisting of this image repeated twice to create "Background #3

<img width="160" height="120" alt="cave background" src="https://github.com/user-attachments/assets/4973cf06-bd53-4746-985b-5cbe1b7039f7" />

Ending background: Final image of the background which is only implemented into the game when the condition is true, creating the ending

<img width="160" height="120" alt="escape rocket" src="https://github.com/user-attachments/assets/63b67ce6-3104-4bc5-9a1f-39077c7d5728" />

Final Demo Video: Demo videos, showcasing the difference in the ending screens depending on what happens when you lose all your lives, meaning game over or when you reach the at the rocket and collide with it.
* [Game Over Run](https://www.youtube.com/watch?v=J-ur2Bq_Zfc)
* [You Win Run](https://www.youtube.com/shorts/WS1tvDOPH3o)


# Citations

* Dr. Peter Jamieson (https://drpeterjamieson.com/) for the starter files: vga_driver.v, vga_driver_to_frame_buf.v, vga_frane.cnx, vga_frame_qip, vga_frame_bb.v, vga_frame_driver.v, vga_frame_inst.v, image.mif, c5_pin_model_dump.
* All color files (.mems or .v) for the images in our game were created by ChatGPT
* ChatGPT helped code a challenging part of the game and explained what and why it gave us that code for our issues
* For the creation of the images for the player, obstacles, background, etc.: Piskel (https://www.piskelapp.com), a website allowing us to create our sprites by hand