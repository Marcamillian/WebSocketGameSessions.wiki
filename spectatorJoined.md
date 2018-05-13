# Purpose

Informs the client that the server has attempted to join the player to the given game as a spectator

| Info  | Value |
|:--:|:--:| 
| Event Name | "spectatorJoined" |
| EventObject | {result: "OK", type: , data:Object} |
| Responding to Request | ["joinSpectator"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/joinSpectator) |

## Data Object

### Success Case data: \<Object\>

``` "data": { gameRef: String } ```

gameRef: 4 character alphanumberic String to identify the game on server

### Fail Case data: \<Object\>

```{"errorMessage": "Error - Join Spectator: **"}```

The errorMessage ** contains a message from the server as to why the join failed
