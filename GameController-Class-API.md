# GameController Class API

This class takes care of a number of the games functionalities, it instantiates other Classes such as Stack that makes the race/ability pairs available for purchase, the ArrayList<> of Player classes, the SerializationHandler Class which handles general client-server communication via serialization of variables from this class and the Race and Ability Classes.

Following is a list of methods used in the GameController Class.

## Notable methods
| Method        | Description |
| ------------- |-------------|
| CreateStack()   |  Creates a stack by running the database methods associated with the Stack class | 
| addPlayers(int amount)  | Runs a for loop which adds players for the game, the int parameter determines the amount of players. |
| removePlayer(int id) | Runs a for loop which removes players from the game. it also makes sure to reassign the player IDs in the new array order. |
| setPair(int playerPos, int stackPos) | Sets the active pair(Ability and Race) of a specified player to a pair from the stack and removes it from the stack. The parameter playerPos is the Position of the player in the player array (0 = player 1, 1 = player 2, etc.). The parameter stackPos the position of the pair in the stack. |
| decline() | Puts the current player into decline. This involves setting his active race to inactive, and adding any currently inactive race back to the stack. The parameter playerPos the position of the player in the GameController.players ArrayList.|