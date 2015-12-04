# Player Class API
This Class represents the player in the game. Most of the methods in this class are used by the players when playing the game.
The Player Class is instantiated in the GameController Class.

## Notable methods
| Method        | Description |
| ------------- |-------------|
| effect()  | This method looks for the type of effect in the database and instantiates the corresponding class as an object. The effect of that particula object is then invoked with specified parameters also found in the database. | 
| takeField() | Checks if this object has enough units to conquer the targeted Field object. If 'true', the targeted field gets assigned the the amount of units needed to take it('defenceValue+1'), and subtracts that amount from this object's units. It also assigns this object as the owner of the unit. If 'false' the method uses the roll() method from the die class which returns an int between 0 and 3. If the returned int added to the units owned by this object, the same happens as in the statement decribed above. If not, nothing happens.|
| conquer() | This method begins with to for loops, one the ArrayList<> _fields_ instantiated in Map Class to see if this object owns any other fields, the other checks the chart of adjacent Field objects. After this there are two statements. The first is entered if the player does not own any fields, it allows the takeField method on the Field objects which are border positions on the map. The Second is entered if the player does own other fields and uses the takeField method on any fields adjacent to any field that the player owns. |
| redeploy() | This method returns all units on the Field objects, except one per Field, to the this object, setting up the redeployment phase.|
| scorePoints() | This method checks if the current player owns any field objects. For each object he owns the integer 'score' goes up by one. |
| getId() | Gets the ID of the current player. |
| setId() | Sets the ID of the current player. |
| getScore() | Method used for accessing the encapsulated integer 'score' in other classes. |
| getScore() | Method used for setting the encapsulated integer 'score' in other classes. |