# Purpose

Informs the client that the server has attempted to join the player to the given game as a spectator

| Info  | Value |
|:--:|:--:| 
| Event Name | "spectatorJoined" |
| EventObject | {result: "OK", type: , data:Object} |
| Response Event | ["gameCreated"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/gameCreated) |

## Data Object
``` "data": { gameRef: String } ```

gameRef: 4 character alphanumberic String to identify the game on server
