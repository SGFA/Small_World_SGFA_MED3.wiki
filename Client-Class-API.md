# Client Class API

Here follows a short list of the most important methods in the Client class, what they do, and how to use them. The Client class connect to the local host on port 5000 using a Transmission Control Protocol (TCP). When the client starts it will try to connect to the server on a separate thread and if successful a unique ID `int PLAYER_ID` is assigned to the host and client. If `int CURRENT_ACTIVE_PLAYER` (the player who has the turn) and `int PLAYER_ID` are equal then the client changes to a listening state. In this state, instead of deserializing objects, the client will start serializing objects on the output stream. 

## Notable methods
| Method        | Description |
| ------------- |-------------|
| connect() | Will try to connect to the server | 
