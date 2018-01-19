# Purpose
Response from server to update client of the result of the joinGame Request


| Info  | Value |
|:--:|:--:| 
| Event Name | "gameJoined" |
| EventObject | {result: "OK", type:"joinGame", data: \<Object\>} |
| Responding To Request | ["joinGame"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/joinGame) |

## Event Object

### Success case data: \<Object\>

`{"gameState": String }`

In the successful case the data in the object is the complete gameState. The structure of the gameState is shown here - [TODO: add this in when page created]

The primary use of this information is to update the display for the player.

### Fail Case data: \<Object\>

`{"errorMessage": "Couldn't create game" }`

The errorMessage is the error message from the server to hopefully more accurately diagnose why the request failed.

