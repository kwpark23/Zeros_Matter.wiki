# Welcome to the Flipsies Wiki.

## Navigation
<a name="top"></a> 
1. [Directory Structure](#direct) 
2. [Major classes and methods](#major)
3. [How to extend the game](#extend)

## <a name="direct"></a>Directory Structure
* `images` is a folder containing BMP files.
* `board.py` contains Python source code.
* `const.py` contains Python source code. 
* `main.py` contains Python source code.
* `player.py` contains Python source code.
* `ui.py` contains Python source code.
* `License.txt` is a text file containing the game's license.

## <a name="major"></a>Major classes and methods
* The `Board` class contains the logic behind all gameplay.
    - lookup: returns possible positions to place stones
    - flip: changes colours of stones from black to white (or vice versa)
    - count_stones: returns number of white and black stones on board

* The `Gui` class visualizes the game.
    - show_game: initializes board with icons from image folder
    - get_mouse_input: returns the location of mouse clicks
    - show_score: updates the score displayed on the game screen

* The `Player` class initializes players and gets input from mouse clicks.
    - get_move: returns a valid move made by the current player

* The `Main` class runs the game.
    - run: uses an object (clock) to help track time and control the game's frame rate
    - restart_flipsies: restarts Flipsies and displays a new, unfilled board

## <a name="extend"></a>How to extend the game

These are four ideas on ways anyone can extend Flipsies. However, there are many more possibilities if
given enough time. 

Option 1: Choose different themes 
    - Change the colour palette by redefining the colour attributes in the `__init__` method of the GUI class 
    - For example, changing `self.theme = (112, 174, 199)` to `self.theme = (128, 0, 128)` will make the background purple 

Option 2: Add an AI player to play against
    - You can add an AI player by importing modules from SerpentAI, which is an API that creates AI bots for any game.
    - To learn more about SerpentAI, click on this [link](https://github.com/SerpentAI/SerpentAI?utm_source=mybridge&utm_medium=blog&utm_campaign=read_more)

Option 3: Change the size of the game board
    - Increase or decrease the size of the board in two steps:
        * Redefine `gui.board_size` with the side length of the new board size measured in pixels 
        * Edit the board.bmp image in Photoshop to reflect the new board size by adding squares

4. Add animations
    - You can animate stone flips using pygame modules
    - To learn more about it, click on this [link](https://loctv.wordpress.com/2016/10/12/simple-animation-in-pygame/)