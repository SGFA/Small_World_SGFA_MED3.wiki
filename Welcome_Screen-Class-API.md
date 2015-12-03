# Welcome_Screen Class API

In this part of the code, it shows the basic visual interface structure of the start page of the entire program. To simplify the gameplay, we use two buttons for navigation. One start button for switching to the next phase and one exit button to terminate the program. There is three basic slick2D build in methods, init, update and render. The list of the methods within this class is down below; it demonstrate that how we used the basic three methods, how we implemented it and how we structured the start page interface.  

## Notable methods
| Method        | Description |
| ------------- |-------------|
| init(GameContainer gc, StateBasedGame sbg)    | Initialise all the graphic elements in this stage of the interface. And navigate the image source to the certain variable. <br> **Sample invocation:**     `background_img = new Image("res/small world.png");`| 
| render(GameContainer gc, StateBasedGame sbg, Graphics g)   | Draw the graphic elements on the screen and initialise the location of the images. Depends on the arguments in the draw() function, the size of the elements also can be adjusted.  <br> **Sample invocation:** `background_img.draw(0, 0, 800, 600);     play_img.draw(180, 270);`  |
| update(GameContainer gc, StateBasedGame sbg, int delta)  | Run the functions which should be update in realtime and the function which should be interact with user input. <br> **Sample invocation:** `gc.getInput().isMousePressed(0);` |
| isMouseOver( ) | Interact with the active area by the certain mouse location.  <br> **Sample invocation:** `if (moa_play.isMouseOver())` |
| getInput().isMousePressed( ) | Set the interaction with the mouse press input.  <br> **Sample invocation:** `if (gc.getInput().isMousePressed(0)) {sbg.enterState(1);}` |
| System.exit(0) | The build in function in slick2D=, which can terminate the entire program.  <br> **Sample invocation:** `System.exit(0);` |
| int getID( ) | One key methods for the BasicGameState game class, which can remote the program switching between different phases. <br> **Sample invocation:** `public int getID() {return 0;}` |


## BasicGameState game class
In slick2d game engine, the BasicGameState game class allows us switch different game phases by enter one integer in the constructor. In this project, all the stage was showed as a number variable, and all the variables have been initialised in the GameHandler class. 

Firstly, create an integer variable : <br> **Sample invocation:**     `	public static final int WELCOME_SCREEN = 0;`

Secondly, by addState function, connect different state variable and the state classes together :  <br> **Sample invocation:**     `this.addState(new Welcome_Screen(WELCOME_SCREEN));`

Thirdly, Call the state number variable, let it display on the screen. And by this.enterState( ) function, set the initial start screen for the program.   <br> **Sample invocation:**     `this.getState(SERVER_SCREEN).init(gc, this);   		this.enterState(WELCOME_SCREEN);`

