# GameHandler Class API

This class extends the Slick2D class StateBasedGame and so serves as the class where we store our game states and launch our program. The game currently features four states; a welcome screen, a server screen, a lobby screen, and a game screen. These states are defined as constant ints and are added to the GameHandler itself via a constructor.

## Notable methods
| Method        | Description |
| ------------- |-------------|
| initStatesList(GameContainer gc)    | Predefined Slick2D method. Initialises states of the game.| 
| setup() | Static method which sets up the game by drawing the window. <br> **Sample invocation:** `GameHandler.setup()`  |