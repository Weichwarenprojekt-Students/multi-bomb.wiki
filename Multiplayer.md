# Messages
Every message extends the base class Message, containing a type.
The type defines how the server handles the message.

## General
- **ErrorMessage:** General message containing a string for errors

## REST-Messages
- **CreateLobby:** Unique lobby name and name of the host
- **JoinLobby:** Name of the lobby and of the player
- **LobbyInfo:** List of active lobbies on the server
- **ServerInfo:** Necessary Information about the server

## Socket-Messages
- **CloseConnection:** Empty message for closing a connection
- **FieldDestroyed:** Position of a destroyed field
- **GameState:** Actual game state
- **ItemAction:** Describes the position where a player used an item
- **ItemCollected:** Describes the position where a player collected an item
- **LobbyState:** All the information about the lobby (players, lobby, etc.)
- **Map:** The map that was selected
- **New Item:** Message of the server when a new item spawns
- **PlayerState:** State of a player during the game
- **Position:** The player's position and direction of looking
- **Respawn:** Makes the player respawn

# REST API
## Server Information
Returns information about the server.

* **Route:**   `/server`
* **Method:**   `GET`
* **Message:**   `ServerInfo`

## Lobby Information
Returns information about the server's lobbies.

* **Route:**   `/lobby`
* **Method:**   `GET`
* **Message:**   `ServerInfo`

## Create Lobby
Create a lobby.

* **Route:**   `/lobby`
* **Method:**   `POST`
* **Message:**   `CreateLobby`

## Join Lobby
Join a lobby.

* **Route:**   `/lobby`
* **Method:**   `POST`
* **Message:**   `JoinLobby`

# Multiplayer Session
![Multiplayer Session](https://user-images.githubusercontent.com/56531978/85026054-7a0bb180-b178-11ea-9291-84f190c374cf.png)