# Purpose
Response from server to update client if it has been readied


| Info  | Value |
|:--:|:--:| 
| Event Name | "playerReady" |
| EventObject | {result: String, type:"readyUp", data: \<Object\>} |
| Responding To Request | ["readyUp"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/readyUp) |

## Event Object

### Success case data: \<Object\>
`"result": "OK"`

`"data" : { "message": "You are ready" }`

The message is a simple string saying that confirms that the player has been set to ready on the server end.


### Fail Case data: \<Object\>
`"result": "failed"`

`"data": {"errorMessage": String }`

The errorMessage is a static message that states that the game couldn't ready the player

