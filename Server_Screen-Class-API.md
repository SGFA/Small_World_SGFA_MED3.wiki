# Server_Screen Class API

In this part of the code, it shows the basic visual interface structure of the server menu page. In this stage, the user can choose between Join the existing online game or as the host for the gameplay.On the left of the screen, all the available server information will appear, on the right side users can choose between to be the client join in the server or be the host by clicking one of the buttons. The back button at the left down corner will transfer the screen to the first page of the game.    

## Notable methods
| Method        | Description |
| ------------- |-------------|
| init(GameContainer gc, StateBasedGame sbg)    | Initialise all the graphic elements in this stage of the interface. And navigate the image source to the certain variable. <br> **Sample invocation:**     `join_btn_img = new Image("res/join_btn_img.png");`| 
| render(GameContainer gc, StateBasedGame sbg, Graphics g)   | Draw the graphic elements on the screen and initialise the location of the images. Depends on the arguments in the draw() function, the size of the elements also can be adjusted.  <br> **Sample invocation:** `join_btn_img.draw(600, 200);`  |
| update(GameContainer gc, StateBasedGame sbg, int delta)  | Run the functions which should be update in realtime and the function which should be interact with user input. <br> **Sample invocation:** `if (gc.getInput().isMousePressed(0)) {sbg.enterState(2);}` |
| isMouseOver( ) | Interact with the active area by the certain mouse location.  <br> **Sample invocation:** `moa_host = new MouseOverArea(gc, host_btn_img, 600, 100);` |
| getInput( ).isMousePressed( ) | Set the interaction with the mouse press input.  <br> **Sample invocation:** `if (gc.getInput( ).isMousePressed(0)) {sbg.enterState(1);}` |
| g.drawString( ) | By calling the graphic variable g and the drawString( ) function. The information with in the bracket will be print out on the screen as a String. Moreover, the start location can be set by define the parameter. <br> **Sample invocation:** `g.drawString("The list of avilable server : " + serverList, 20, 100);` |
| System.exit(0) | The build in function in slick2D=, which can terminate the entire program.  <br> **Sample invocation:** `System.exit(0);` |
| int getID( ) | One key methods for the BasicGameState game class, which can remote the program switching between different phases. <br> **Sample invocation:** `public int getID() {return 0;}` |

