# MapTwoPlayer Class API

This class takes care of setting attributes and defining adjacent Field objects, along with instantiating the many Field objects required for the two player map in Small World.

What follows is a list of methods appearing in MapTwoPlayer.


## Notable methods
| Method        | Description |
| ------------- |-------------|
| instantiateFields() throws SlickException   | Instantiates all the Field objects for a two player map, adds all of the Field objects to an Arraylist<> and gives each Field object a TerrainType enumerator. It also sets an Image for each Field object so it can be represented graphically on a map. throws SlickException throws exception if the program is unable to localize the images. <br> **Sample invocation:** `field1pt1 = new Field(TerrainType.WATER, fields,    0, 56, new Image("assets/maps/two_players/field1pt1.png"));`  | 
| setAttributes()              | This method uses boolean variables, declared in the Field Class, to set whether a Field object contains any magic, mines or mountains which the Race/ Ability classes can interact with. <br> **Sample invocation:** `field1pt2.setContainsMagic(true);`  |
| setBorders() | Uses boolean variables, declared in the Field Class, to set which Field objects are on the outer borders on the two player map. <br> **Sample invocation:** `map.field1pt1.setDefenceValue(3);` |
| getTerrainType() | Returns a String containing the terrain type of the Field. Note that this variable cannot be set, as it is locked upon instantiation of the Field using an enumerator. <br> **Sample invocation:** `field1pt1.setBorderPosition(true);` |
| defineAdjacencies() | Makes a chart of which Field objects are adjacent to one and other, this affects how the Player class can interact with them. <br> **Sample invocation:** `field1pt1.adjacencies.add(field1pt2);` |