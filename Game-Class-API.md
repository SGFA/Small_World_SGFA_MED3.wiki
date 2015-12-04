# Game Class API

This class is dedicated to the rendering of the map screen, which is also the central gameplay screen. The player interacts by clicking on the board or the various buttons. There is three basic Slick2D built-in methods; init, update and render. The list of the methods within this class is down below; it demonstrates that how we used the basic three methods, how we implemented it and how we structured the start page interface.   

## Notable methods
| Method        | Description |
| ------------- |-------------|
| init(GameContainer gc, StateBasedGame sbg)    | Predefined Slick2D method. Initialises all the graphic elements in this stage of the interface.  <br>| 
| render(GameContainer gc, StateBasedGame sbg, Graphics g)   |  Predefined Slick2D method. Draws the graphic elements on the screen and initialise the location of the images. Depending on the arguments in the draw() function, the size of the elements also can be adjusted.    |
| update(GameContainer gc, StateBasedGame sbg, int delta)   | Predefined Slick2D method. Runs the functions which should be updated in realtime, and the function which should interact with user input. |
| updateFields(GameContainer gc) | Takes a target GameContainer as a parameter. Runs through and updates the rendering of all fields. Also runs the conquer method on the field you click.   |
| int getID( ) | Predefined Slick2D method. One of the key methods for the BasicGameState game class, which can control the program switching between different screens - so-called phases - or IDs. |