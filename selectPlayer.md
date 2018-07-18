# Purpose
Requests that the named player be selected for government or power targetting.

| Info  | Value |
|:--:|:--:| 
| Event Name | "selectPlayer" |
| EventObject | {"targetPlayerName": String} |
| Response Event | ["playerSelected"](https://github.com/Marcamillian/WebSocketGameSessions/wiki/playerSelected) |

targetPlayer is the name of the player that you want to nominate

NB - will throw an error if the player selected is dead

