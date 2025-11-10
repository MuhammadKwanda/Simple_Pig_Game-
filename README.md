🎲 Dice Game

A simple console-based dice game built with Python.

🧠 Overview

This is a simple Python dice game for 2 to 4 players.
Each player rolls a dice to earn points, but if a player rolls a 1, they lose all points earned in that turn.
The first player to reach 50 points wins the game.

⚙️ Requirements

Python 3.x

🚀 How to Run

Save the code in a file named dice_game.py

Open your terminal or command prompt.

Run the program:

python dice_game.py

🎮 How to Play

The program asks for the number of players (between 2 and 4).

Each player takes turns rolling the dice.

Rolling a 1 ends your turn and resets your round score to 0.

You can choose to roll again or hold to keep your round score.

The first player to reach 50 or more points wins!

💡 Example Gameplay
enter the number of players. (2 - 4): 2

player number 1 turn has just started

Your total score is:  0

would you like to roll(y)? y
You rolled a: 4
Your score is:  4
would you like to roll(y)? y
You rolled a: 3
Your score is:  7
would you like to roll(y)? n
Your total score is:  7

player number 2 turn has just started
...
player number 1 is the winner with a score of:  50

🛠️ Tools Used

Python Standard Library (random module)
