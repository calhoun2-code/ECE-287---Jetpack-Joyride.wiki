# Background Information

For ECE 287, we chose to recreate a similar game to the game "Jetpack Joyride." In the original game, it continues endlessly until you die, and you can collect power-ups throughout the game and gain different vehicles/jetpacks by collecting coins. However, for time and complexity reasons, we have decided to not include any power-ups or changes to the jetpack/vehicle, and instead repurposed what the coins do in our game.

# Design
The goal of our game is to reach the ending of the game, which is to escape the lab and reach the rocket, all while avoiding losing all three lives and collecting as much coins as you can, which speeds up the game depending on the amount of coins you have collected. This game consists of multiple Verilog files (i.e., game_control.v, coin_counter.v, hearts_lives.v, obstalce_draw.v, etc.) which are then instantiated into the top module, vga_driver_to_frame_buf.v. 

### Game's VGA

### Controls
Our game is controlled using the buttons and switches on the FPGA board. We will only be using the FPGA for the movement of the character(up, right and left) and the distance traveled (pixels...) on the seven-segment display. There is no down movement in the game; that is a set parameter/constraint of the game where you fall "naturally" due to gravity.
* Move up: KEY[0]
* Move right: KEY[2]
* Move left: KEY[3]
* Reset: SW[0]

### Features
* Hearts: There are three hearts/lives located within the top left corner of the screen, and when the character collides with an obstacle, you lose a heart. After a one-second delay, the game resumes again. If you lose all three lives, the game over screen pops up, and the game is over. To create this as code, we saved the hearts into a 2 bit register (output reg [1:0] hearts;) and for the delay, we implemented it within our game_control.v file, which controls any/all game logistics (i.e., player movement, obstacle movement, gravity, etc.) and set the delay as a parameter to be called on when the right conditions are met (parameter RESTART_DELAY = 28'd50000000;).
* Coins: To create the randomized coin patterns and spawning pattern, we used a mix of for loops, LSFR's and always blocks. 
* Obstacles: To create the randomized spawning pattern of the obstacles, we used a mix of for loops, LSFR's and always blocks.
  * Lasers:
  * Rockets:
* Game-Over Screen: Once you lose all your lives, a game over screen pops up and a small red border around the outside edge of the game. We created this in our game by
* Success Screen: Once the player collides with the rocket at the end of the game, a you win screen pops up with a small green border around the outside edge of the game. We created this in our game by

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
* Some lines of code in our Verilog files were also created with some help from ChatGPT
* For the creation of the images for the player, obstacles, background, etc.: Piskel (https://www.piskelapp.com), a website allowing us to create our sprites by hand