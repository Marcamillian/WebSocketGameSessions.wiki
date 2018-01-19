
# Purpose
Response from server to update client of the result of the leaveGame Request


| Info  | Value |
|:--:|:--:| 
| Event Name | "gameLeft" |
| EventObject | {result: "OK/"failed", type:"leaveGame", data: \<Object\>} |
| Responding To Request | ["leaveGame"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/leaveGame) |

## Event Object

### Success case data: \<Object\>

`{"message": "Left game XXXX"}`

The message is a simple string saying that confirms that the player has been removed from the game.


### Fail Case data: \<Object\>

`{"errorMessage": String}`

The errorMessage is a static message that states that the game couldn't be left.

