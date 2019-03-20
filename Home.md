# Welcome to Flipsies Documentation page.

## Directory Structure
* `images` contains all BMP files used in the game
* `board.py` contains Python source code.
* `const.py` contains Python source code.
* `main.py` contains Python source code.
* `player.py` contains Python source code.
* `ui.py` contains Python source code.

## Major classes and methods
* The `Board` class contains game logic behind the game. We have to keep track of positions of black and white stones and determine where you can place the stones. Also, once the stones are places, we have to know how many stones to flip in certain directions. We will also keep track of the score so at the end of the game, a winner can be determined based on who has most stones on the board.


* The `Gui` class will help visualize the game. Since we will be using pygame to run our game, most of the pygame modules will be implemented in this class.  

* The `Player` class will implements players who will participate in the game and gets input from clicking mouse.

* The `Main` class  is where you run the game. Player can keep playing until they decide to terminate the game.
-
