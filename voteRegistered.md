# Purpose
Response from server to update client of the result of the castVote Request


| Info  | Value |
|:--:|:--:| 
| Event Name | "voteRegistered" |
| EventObject | {result: String, type:"castVote", data: \<Object\>} |
| Responding To Request | ["castVote"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/castVote) |

## Event Object

### Success case data: \<Object\>
`"result": "OK"`

`"data" : { "message": "Vote cast: Boolean" }`

Message is a string that indicates that the vote has been cast and what vote (true/false) was registered.


### Fail Case data: \<Object\>
`"result": "failed"`

`"data": {"errorMessage": String }`

The errorMessage is a static message that states that the vote couldn't be registered
