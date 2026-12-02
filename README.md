# Project 2: Simon Says – Arduino Memory Game

## Project Overview

This project is a Simon Says memory game made using an Arduino Uno, two LEDs, two buttons, and a Piezo speaker. The goal of the game is to remember a random sequence of lights and repeat it by pressing the correct buttons. Each time the player completes a level, another light is added to the sequence, making the game more difficult.

## How to Run the Game

Connect the circuit and plug the Arduino Uno into a computer using a USB cable. Open the Arduino source code in the Arduino IDE, select the correct board and port, and upload the code. The game will start automatically and play an introductory tune. The Serial Monitor can also be opened at 9600 baud to view the current level, button presses, and results.

## How to Play

The game starts by flashing one random LED. Each light stays on for 250 milliseconds. The player must remember the order of the lights and repeat the sequence using the left and right buttons. The player has three seconds to press each button. If the player repeats the sequence correctly, the speaker plays a success sound and the game moves to the next level. If the player presses the wrong button or runs out of time, the speaker plays an error sound followed by a game-over tune. The player wins by completing all 20 levels. A new game automatically starts after three seconds.


Eric and Adrain

