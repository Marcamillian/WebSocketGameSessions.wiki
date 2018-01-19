# Purpose
Response from server to update client of the result of the discardPolicy Request


| Info  | Value |
|:--:|:--:| 
| Event Name | "policyDiscarded" |
| EventObject | {result: String, type:"discardPolicy", data: \<Object\>} |
| Responding To Request | ["discardPolicy"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/discardPolicy) |

## Event Object

### Success case data: \<Object\>
`"result": "OK"`

`"data" : { "message": "Policy discarded: Boolean" }`

The message is a simple string confirming the alignment of the policy that was discarded.


### Fail Case data: \<Object\>
`"result": "failed"`

`"data": {"errorMessage": String }`

The errorMessage is a static message that states that the card couldn't be discarded

