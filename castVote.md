# Purpose
Requests the server to create a new game

| Info  | Value |
|:--:|:--:| 
| Event Name | "castVote" |
| EventObject | {"vote": Boolean} |
| Response Event | ["voteRegistered"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/voteRegistered) |


## Event Object
The event object should have a single boolean value named vote that indicates whether the player agrees with the government (true) or disagrees with the proposed Government (false).