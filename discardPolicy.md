# Purpose
Requests the server to create a new game

| Info  | Value |
|:--:|:--:| 
| Event Name | "discardPolicy" |
| EventObject | {"policyDiscard": String} |
| Response Event | ["policyDiscarded"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/policyDiscarded) |

## EventObject

policyDiscard is a string (either "fascist" or "liberal") indicating which card the player wanted to discard from the policy hand that was drawn in the legislative session.
