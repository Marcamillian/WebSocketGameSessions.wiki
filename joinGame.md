# Purpose
Joins the client to a particular game

| Info  | Value |
|:--:|:--:| 
| Event Name | "joinGame" |
| EventObject | {playerName: String, gameRef: String} |
| Response Event | ["gameJoined"]() |

## Event Object

The playerName is visibly what the player will be seen as by the other players. It is a simple string

The gameRef is a 4 character alphanumeric string that identifies each game on the server side.

