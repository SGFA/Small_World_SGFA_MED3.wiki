# Lobby_Screen Class API

In this part of the code, it shows the basic visual interface structure of user connection information. Six rectangles appear on the screen, demonstrate there could be Maxim 6 players in one gameplay. The rectangle will turn green if the user has been connected to the server. In this project, as the host user, when two users have been connected to the server, the launch button will appear, and by clicking the launch button the gameplay would start. There is three basic slick2D build in methods, init, update and render. The list of the methods within this class is down below; it demonstrate that how we used the basic three methods, how we implemented it and how we structured the start page interface.  

## Notable methods
| Method        | Description |
| ------------- |-------------|
| init(GameContainer gc, StateBasedGame sbg)    | Initialise all the graphic elements in this stage of the interface. And navigate the image source to the certain variable. <br> **Sample invocation:**     `background_img = new Image("res/small world.png");`| 
| render(GameContainer gc, StateBasedGame sbg, Graphics g)   | Draw the graphic elements on the screen and initialise the location of the images. Depends on the arguments in the draw() function, the size of the elements also can be adjusted.  <br> **Sample invocation:** `background_img.draw(0, 0, 800, 600);     play_img.draw(180, 270);`  |
| update(GameContainer gc, StateBasedGame sbg, int delta)  | Run the functions which should be update in realtime and the function which should be interact with user input. <br> **Sample invocation:** `gc.getInput().isMousePressed(0);` |
| isMouseOver( ) | Interact with the active area by the certain mouse location.  <br> **Sample invocation:** `if (moa_play.isMouseOver())` |
| getInput( ).isMousePressed( ) | Set the interaction with the mouse press input.  <br> **Sample invocation:** `if (gc.getInput( ).isMousePressed(0)) {sbg.enterState(1);}` |
| display( ) | The build in function in slick2D=, which can terminate the entire program.  <br> **Sample invocation:** `			launch_btn.display();` |
| setColor( )| By using the default function setColor( ), user can modify the color for the current element. By changing the arguments, new color beyond the system pre defined color can be set.  <br> **Sample invocation:** `g.setColor(new Color(50, 255, 50));` |
| initialize( ) | By calling the initialise( ) function, the number of the player and the map would be reset to the beginning of the game. <br> **Sample invocation:** `GameController.initialize( );` |
| stop( ) | This function stops a thread immediately in the program. <br> **Sample invocation:** `Server.stop( );` |
| listen( ) | By using the listen( ) function, the available server address can be tracked.  <br> **Sample invocation:** `			Server.listen();` |
| connect( ) | Check the socket information from the Ip address, either create a new socket for the connection or connect to the existing host game.  <br> **Sample invocation:** `Client.connect("127.0.0.1");` |
| int getID( ) | One key methods for the BasicGameState game class, which can remote the program switching between different phases. <br> **Sample invocation:** `public int getID( ) {return 0;}` |


## Check the user connection
In this phase of the game, the number and the connection of the user would be checked. In this project, when the amount of users bigger than 2, only the host user can start the game by clicking the launch button to switch to the gameplay phase.
<br> **Sample invocation:** `if (launch_btn.isPressed( ) && isHost && GameController.players.size( ) > 1) `

To simplify the interface, we use six rectangles to indicate the users. When the user has been connected into the game ,then the rectangle would turn to green, and trigger the launch button on the host screen. <br> **Sample invocation:** `if (i + j * 3 < GameController.players.size())  g.setColor(new Color(50, 255, 50)); `







