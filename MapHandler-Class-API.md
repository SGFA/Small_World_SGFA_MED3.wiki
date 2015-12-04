# MapHandler Class API

This short class serves to handle instantiation of the current map based on the amount of active players. It does so using its initialize(int playerCount) method. Currently, the project only supports a two player map, but more map types classes could feasibly be created and inserted here.

## Notable methods
| Method        | Description |
| ------------- |-------------|
| initialize(int playerCount)| Static method which uses a switch which different cases to instantiate a map based on the playerCount parameter. <br> **Sample invocation:**     `Maphandler.initialize(2);`| 