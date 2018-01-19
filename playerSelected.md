

# Purpose
Response from server to update client of the result of the selectPlayer Request


| Info  | Value |
|:--:|:--:| 
| Event Name | "gameLeft" |
| EventObject | {result: String, type:"selectPlayer", data: \<Object\>} |
| Responding To Request | ["selectPlayer"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/selectPlayer) |

## Event Object

### Success case data: \<Object\>
`"result": "OK"`

`"data" : { "message": "\<playerName\> selected" }`

The message is a simple string saying that confirms that the player has been selected.


### Fail Case data: \<Object\>
`"result": "failed"`

`"data": {"errorMessage": String }`

The errorMessage is a static message that states why the player couldn't be selected.

