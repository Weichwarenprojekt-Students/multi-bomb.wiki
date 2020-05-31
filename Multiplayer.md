## Communication

### Message formats

General format `{id: x, data: y}`

In-Game
- Position `{id:0, data: [x,y,o]}` where x and y are coordinates on the map and o is the orientation
- Item action `{id:1, data: {type: a, pos:[x,y]}}` where a is the id of the item and x and y are positions in the 2D array of the map
- Hit `{id:3, data: player_id}`
- Item collected
- Field destroyed
- Game end `{id:4, winner: player_id}` (ranking?) ???

Lobby management
- game start
- "you are lobby leader"
- player joined/left
- map data