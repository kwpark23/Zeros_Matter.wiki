# Welcome to the Flipsies Wiki.

## Directory Structure
* `images` is a folder containing BMP files.
* `board.py` contains Python source code.
* `const.py` contains Python source code.
* `main.py` contains Python source code.
* `player.py` contains Python source code.
* `ui.py` contains Python source code.
* `License.txt` is a text file containing the game's license.

## Major classes and methods
* The `Board` class contains game logic behind the game.
    - lookup: returns possible positions to place stones
    - flip: change colors of stones
    - count_stones: return number of white and black stones on board

* The `Gui` class will help visualize the game. 
    - show_game:
    - get_mouse_input:
    - show_score:

* The `Player` class will implements players who will participate in the game and gets input from clicking mouse.
    - get_move: calls a few functions to execute the move made by the player.

* The `Main` class  is where you run the game. 
    - run: uses an object, clock, to help track time and control the game's frame rate.
    - restart_flipsies: restarts Flipsies and displays a new, unfilled board.
