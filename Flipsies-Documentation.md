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
* The `Board` class contains game logic behind the game.
    - lookup: returns possible positions to place stones
    - flip: changes colors of stones
    - count_stones: returns number of white and black stones on board

* The `Gui` class will help visualize the game. 
    - show_game: initializes board with icons from image folder
    - get_mouse_input: returns the location of mouse clicks
    - show_score: returns the current score on the game screen

* The `Player` class will implements players who will participate in the game and gets input from clicking mouse.
    - get_move: returns the valid move made by current player

* The `Main` class  is where you run the game. 
    - run: uses an object, clock, to help track time and control the game's frame rate.
    - restart_flipsies: restarts Flipsies and displays a new, unfilled board.

## <a name="extend"></a>How to extend our game

1. Add an AI player to play against
    - You can add an AI player by importing modules from SerpentAI, which is an API that creates AI bots to any game.
    - To learn more about it, click on this [link](https://github.com/SerpentAI/SerpentAI?utm_source=mybridge&utm_medium=blog&utm_campaign=read_more)

2. Choose different themes 
    - Change the colour palette by redefining the colour attributes in the initializer of the GUI class. 
    - For example, changing `self.theme = (112, 174, 199)` to `self.theme = (128, 0, 128)` will make the background purple. 

3. Create a bigger game board
    - Increase or decrease the size of the board in two steps:
        * Redefine `gui.board_size` as the new board size
        * Edit the board.bmp image to reflect the new size

4. Add animations
    - You can animate stone flips from pygame modules
    - To learn more about it, click on this [link](https://loctv.wordpress.com/2016/10/12/simple-animation-in-pygame/)
