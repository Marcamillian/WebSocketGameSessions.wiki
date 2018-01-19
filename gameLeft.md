
# Purpose
Response from server to update client of the result of the leaveGame Request


| Info  | Value |
|:--:|:--:| 
| Event Name | "gameLeft" |
| EventObject | {result: "OK", type:"gameCreate", data: \<Object\>} |
| Responding To Request | ["leaveGame"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/leaveGame) |

## Event Object

### Success case data: \<Object\>

`{"gameRef": "XXXX"}`

In the successful case the data in the object is the **gameRef**. This is a 4 character alphanumberic **string** which allows the server to identify particular games.

The primary use of this information is to pass to allow players to join a particular game. 

### Fail Case data: \<Object\>

`{"errorMessage": "Couldn't create game", "internalMessage: String }`

The errorMessage is a static message that states that the game couldn't be created. The internalMessage is the error message from the server to hopefully more accurately diagnose why the request failed.

