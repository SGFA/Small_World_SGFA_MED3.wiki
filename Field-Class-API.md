# Field Class API

Here follows a short list of the most important methods in the Field class, what they do, and how to use them. The basic idea is to instantiate a Map class (for instance our MapTwoPlayer), and then run the methods on the Field instances contained within this object. For the purpose of this API, imagine we have instantiated a Map of the type MapTwoPlayer like so - perhaps inside our Board class or wherever we need it: 

`MapTwoPlayer map = new MapTwoPlayer();`

Note that the Fields we likely need have already been instantiated inside the respective Map classes. So ideally, you won't have to instantiate more. However, if you do find yourself in need, there's a quick description of how to instantiate a Field below the method list.

## Notable methods
| Method        | Description |
| ------------- |-------------|
| isAdjacentTo(Field otherField)    | Checks if this field is adjacent to otherField and returns either true or false. <br> **Sample invocation:** `if (map.field1pt1.isAdjacentTo(map.field1pt2) // do stuff`  | 
| getDefenceValue()                 | Returns the defence value of the Field, which is an int that determines how hard the field is to conquer and defaults to 2. <br> **Sample invocation:** `if (map.field1pt1.getDefenceValue()!=2) // do stuff`  |
| setDefenceValue(int defenceValue) | Sets the defence value of the Field, which is an int that determines how hard the field is to conquer and defaults to 2. Useful when placing units. <br> **Sample invocation:** `map.field1pt1.setDefenceValue(3);` |
| getTerrainType() | Returns a String containing the terrain type of the Field. Note that this variable cannot be set, as it is locked upon instantiation of the Field using an enumerator. <br> **Sample invocation:** `if (map.field1pt1.getTerrainType().equals("Water")) // do stuff;` |
| isBorderPosition() | Returns true if this field is a border position on the board. Useful for determining invasion points. <br> **Sample invocation:** `if (map.field1pt1.isBorderPosition()) // do stuff;` |
| isConquerable() | Returns true if this field is conquerable. Water fields are not. <br> **Sample invocation:** `if (map.field1pt1.isConquerable()) // do stuff;` |

## Creating Field instances
Should you find yourself in the need of creating new Field instances - most likely when constructing a new Map class - it's important to note that you need to feed it with a type from our enumerator as a parameter. This locks in the terrain type upon instantiation. It's also documented in our javadocs, but just in case, a sample instantiation would look like this:

`Field fieldXptY = new Field(TerrainType.FARMLAND)`

Upon instantiation, a field will do a couple of things by default using the class' constructor; the defence value will be set to 2 and conquerable will be set to false if the field is water. However, you still need to run the set methods for whether a field contains a mountain / magic / mines (set to false by default), and whether a field is a border region. See the MapTwoPlayer class for an example of how instantiation can be structured in methods.