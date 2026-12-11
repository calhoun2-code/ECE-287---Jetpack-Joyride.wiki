# Background Information

For ECE 287, we chose to recreate a similar game to the game "Jetpack Joyride." In the original game, it continues endlessly until you die, and you can collect power-ups throughout the game and gain different vehicles/jetpacks by collecting coins. However, for time and complexity reasons, we have decided to not include any power-ups or changes to the jetpack/vehicle, and instead repurposed what the coins do in our game.

# Design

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

# Citations

* Dr. Peter Jamieson (https://drpeterjamieson.com/) for the starter files: vga_driver.v, vga_driver_to_frame_buf.v, vga_frane.cnx, vga_frame_qip, vga_frame_bb.v, vga_frame_driver.v, vga_frame_inst.v, image.mif, c5_pin_model_dump.
* All color files (.mems or .v) for the images in our game were created by ChatGPT
* Some lines of code in our Verilog files were also created with some help from ChatGPT