# Client and Server
## Common Information
The Client and Server are both 'Singletons'. This means that only one instance of them can exist and these instances can be accessed from anywhere without holding a reference.

The Client and Server both use extensive logging. See the Logging page for more information.

### getInstance()
To get an instance use the `getInstance()` method
```C#
Client.getInstance()
Server.getInstance()
```
***Don't store references to these, always use ***`getInstance()`

The `getInstance()` method takes an optional boolean argument. Set this to true if you are expecting a new instance to be created. E.g. **DO** use ```Server.getInstance(true)``` when you want to start the Server. **DON'T** use ```Server.getInstance(true)``` when accessing the Server during a game as you could accidental create a server when you don't want one.

Both the Client and the Server have a `bool has_instance` attribute.

### Starting the Server/Client
To start the Server use this:
```C#
Server.getInstance().Start()
```
To start the Client use this:
```C#
Client.getInstance().Connect(string IP, string Password="", string Name="")
```
- The password is set by the Server, see the Server section further down this page. If no password is set leave it blank.
- The Name is your Client's name. This doesn't have to be unique as the Server assigns unique IDs to each player.
- The IP shouldn't contain the port, e.g. `127.0.0.1`

The Server has an `is_running` attribute and the client has a `connected` attribute.

### Stopping the Server/Client
`NetworkController.Shutdown()` shuts both down. See the Setup page for more details

You can use `Server.getInstance().Stop()` or `Client.getInstace().Stop()`. To get a new Client or Server use `.getInstace(true)`

## Server
### Setting the password
Either of the following work for setting a password:
```C#
Server.getInstance().Start(password);
Server.getInstance().password = password;
```
Don't set the password argument or leave it as an empty string to set no password

### Sending a message
To send a message use 
```C#
Server.getInstance().SendMessage(int ID, byte[] message, bool require_response = false)
```
- The ID is the player ID
- See the example below for how to get the message byte[]
- *Require response is currently unused so leave it blank or as false*

Example:
```C#
Server.getInstance().SendMessage(playerID, ServerOtherClientInfoPacket.Build(0, playerAbout.ID, playerAbout.Name));
```

### Kicking a player from the Server
Use:
```C#
Server.getInstance().RemovePlayer(int playerID);
```
To remove a player from the server.

### Actions
Set these to make actions occur when something happens.
```C#
Server.getInstance().Action = () => {/* code on event */};

// Useful for showing Server information on screen
ServerInfoUpdateAction() // Run when the Server.ServerInfo updates (see Logging for more information)
AcceptClientUpdateAction() // Run when the accept client thread logs something (Server.AcceptClientThreadInfo)
RecieveUpdateAction() // Run when the receive thread logs something (Server.RecieveThreadInfo)
SendUpdateAction() // Run when the send thread logs something (Server.SendThreadInfo)

OnPlayerJoinAction()
OnPlayerLeaveAction()
```

## Client
### Sending a message
To send a message use 
```C#
Client.getInstance().SendMessage(byte[] message, bool require_response = false)
```
- The ID is the player ID
- See the example below for how to get the message byte[]
- *Require response is currently unused so leave it blank or as false*

Example:
```C#
Client.getInstance().SendMessage(ClientPingPacket.Build(0));
```
### Actions
Set these to make actions occur when something happens.
```C#
Server.getInstance().Action = () => {/* code on event */};

// Useful for showing Server information on screen
ClientInfoUpdateAction() // Run when the Client.ClientInfo updates (see Logging for more information)
ConnectUpdateAction() // Run when the connect thread logs something (Client.ConnectThreadInfo)
RecieveUpdateAction() // Run when the receive thread logs something (Client.RecieveThreadInfo)
SendUpdateAction() // Run when the send thread logs something (Client.SendThreadInfo)

DisconnectAction() // Run on local Client disconnect
OnPlayerUpdateAction() // Run when new information is received about a player
OnPlayerDisconnectAction() // Run when a Client disconnects from the server
```
