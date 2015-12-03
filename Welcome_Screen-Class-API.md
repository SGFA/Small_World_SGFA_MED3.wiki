# Welcome_Screen Class API

In this part of the code, it shows the basic visual interface structure of the start page of the entire program. To simplify the gameplay, we use two buttons for navigation. One start button for switching to the next phase and one exit button to terminate the program. There is three basic slick2D build in methods, init, update and render. The list of the methods within this class is down below; it demonstrate that how we used the basic three methods, how we implemented it and how we structured the start page interface.  

## Notable methods
| Method        | Description |
| ------------- |-------------|
| init(GameContainer gc, StateBasedGame sbg)    | Initialise all the graphic elements in this stage of the interface. And navigate the image source to the certain variable. <br> **Sample invocation:**     background_img = new Image("res/small world.png");| 
| render(GameContainer gc, StateBasedGame sbg, Graphics g)   | Returns the defence value of the Field, which is an int that determines how hard the field is to conquer and defaults to 2. <br> **Sample invocation:** `if (map.field1pt1.getDefenceValue()!=2) // do stuff`  |
| update(GameContainer gc, StateBasedGame sbg, int delta)  | Sets the defence value of the Field, which is an int that determines how hard the field is to conquer and defaults to 2. Useful when placing units. <br> **Sample invocation:** `map.field1pt1.setDefenceValue(3);` |
| isMouseOver() | Returns a String containing the terrain type of the Field. Note that this variable cannot be set, as it is locked upon instantiation of the Field using an enumerator. <br> **Sample invocation:** `if (map.field1pt1.getTerrainType().equals("Water")) // do stuff;` |
| getInput().isMousePressed( ) | Returns true if this field is a border position on the board. Useful for determining invasion points. <br> **Sample invocation:** `if (map.field1pt1.isBorderPosition()) // do stuff;` |
| System.exit(0) | Returns true if this field is conquerable. Water fields are not. <br> **Sample invocation:** `if (map.field1pt1.isConquerable()) // do stuff;` |
| int getID() | Returns true if this field is conquerable. Water fields are not. <br> **Sample invocation:** `if (map.field1pt1.isConquerable()) // do stuff;` |


## Creating Field instances
Should you find yourself in the need of creating new Field instances - most likely when constructing a new Map class - it's important to note that you need to feed it with a type from our enumerator as a parameter. This locks in the terrain type upon instantiation. It's also documented in our javadocs, but just in case, a sample instantiation would look like this:

`Field fieldXptY = new Field(TerrainType.FARMLAND)`

Upon instantiation, a field will do a couple of things by default using the class' constructor; the defence value will be set to 2 and conquerable will be set to false if the field is water. However, you still need to run the set methods for whether a field contains a mountain / magic / mines (set to false by default), and whether a field is a border region. See the MapTwoPlayer class for an example of how instantiation can be structured in methods.