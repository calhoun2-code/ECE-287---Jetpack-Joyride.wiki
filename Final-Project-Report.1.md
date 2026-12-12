# Background Information

For ECE 287, we chose to recreate a similar game to the game "Jetpack Joyride." In the original game, it continues endlessly until you die, and you can collect power-ups throughout the game and gain different vehicles/jetpacks by collecting coins. However, for time and complexity reasons, we have decided to not include any power-ups or changes to the jetpack/vehicle, and instead repurposed what the coins do in our game.

# Design
This game consists of multiple Verilog files (i.e., game_control.v, coin_counter.v, hearts_lives.v, obstalce_draw.v, etc.) which are then instantiated into the top module, vga_driver_to_frame_buf.v. 

### Game's VGA

### Controls
Our game is controlled using the buttons and switches on the FPGA board. We will only be using the FPGA for the movement of the character(up, right and left) and the distance traveled (pixels...) on the seven-segment display. There is no down movement in the game; that is a set parameter/constraint of the game where you fall "naturally" due to gravity.
* Move up: KEY[0]
* Move right: KEY[2]
* Move left: KEY[3]
* Reset: SW[0]

### Features
* Hearts:
* Coins:
* Obstacles:
  * Lasers:
  * Rockets:
* Game-Over Screen:
* Success Screen:
# Results & Conclusions
Overall, I would say the game was successful in the sense that we provided a working, finished and similar game to the original in time. However, we believe we should've either started the project sooner or spent more time after hours in the lab, making sure we understood the harder parts of the code where we asked AI tools for help and support. If we were to redo this project, we would probably choose a different game, which is both challenging for us, however, with it still being doable for us, and rather with less help for the AI tool.

# Videos & Demos

Background #1 of "scrolling" background:

<img width="160" height="120" alt="lab w_door background" src="https://github.com/user-attachments/assets/4529d75b-10da-4044-874b-cb365c2660ee" />
<img width="160" height="120" alt="lab w_no door background" src="https://github.com/user-attachments/assets/3974e6ba-ece8-4562-9841-16cab584c4f1" />

Background #1 of "scrolling" background:

<img width="160" height="120" alt="fish w_shark background" src="https://github.com/user-attachments/assets/71cbc7f2-e874-40a5-b236-fb70b3d6e169" />
<img width="160" height="120" alt="fish w_turtle background" src="https://github.com/user-attachments/assets/32ba039c-4e75-443f-9512-0bdde10c99ef" />

Background #1 of "scrolling" background:

<img width="160" height="120" alt="cave background" src="https://github.com/user-attachments/assets/4973cf06-bd53-4746-985b-5cbe1b7039f7" />

Ending background:

<img width="160" height="120" alt="escape rocket" src="https://github.com/user-attachments/assets/63b67ce6-3104-4bc5-9a1f-39077c7d5728" />

Final Demo Video:
* [Game Over Run](https://www.youtube.com/watch?v=J-ur2Bq_Zfc)
* [You Win Run](https://www.youtube.com/shorts/WS1tvDOPH3o)


# Citations

* Dr. Peter Jamieson (https://drpeterjamieson.com/) for the starter files: vga_driver.v, vga_driver_to_frame_buf.v, vga_frane.cnx, vga_frame_qip, vga_frame_bb.v, vga_frame_driver.v, vga_frame_inst.v, image.mif, c5_pin_model_dump.
* All color files (.mems or .v) for the images in our game were created by ChatGPT
* Some lines of code in our Verilog files were also created with some help from ChatGPT