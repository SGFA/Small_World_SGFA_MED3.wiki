# Server Class API

Here follows a short list of the most important methods in the Server class, what they do, and how to use them. The Server class listens on port 5000 for incoming connections using a Transmission Control Protocol (TCP) to ensure that packets are not lost over the network. When the server starts it will listen for clients in a new thread. After the client connects a nested class is called and starts serializing data on the output stream. In addition an unique ID `int PLAYER_ID` is assigned to the host and client. If `int CURRENT_ACTIVE_PLAYER` (the player who has the turn) and `int PLAYER_ID` are not equal then the server changes to a waiting state. In this state, instead of serializing objects, the server will start listening for incoming packets on the input stream and deserialize them. 

## Notable methods
| Method        | Description |
| ------------- |-------------|
| init() | Initiates the server | 
| listen() | Listens for clients|
| stop() | Stops the server|