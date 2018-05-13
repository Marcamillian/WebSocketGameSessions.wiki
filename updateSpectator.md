
# Purpose
Sent from server when something has changed an element of the game. Differs from updateGameState as there is no privateInfo


| Info  | Value |
|:--:|:--:| 
| Event Name | "updateSpectator" |
| EventObject | {result: "OK", type:"updateGameState", data: \<Object\>} |
| Responding To Request | Any request from any player that successfully changes gameState |

## Data Object
`"data" : { gameRef: String, gameState: <Object> }`

gameRef: 4 character alphanumeric String to identify the game on either end

[gameState](https://github.com/Marcamillian/WebSocketGameSessions/wiki/gameState): Object containing all of the public information about the game

```
{
  "gameRef": String;
  "gameState": {
    "players":Array[{
      "playerName": String,
      "president": Boolean,
      "chancellor": Boolean,
      "ready": Boolean,
      "prevGov":Boolean,
      "proposedChancellor":Boolean,
      "voteCast": Boolean/undefined
    }],
    "voteFailTrack": Array[Boolean],
    "policyTrackFascist": Array[Boolean],
    "policyTrackLiberal":Array[Boolean]
  }
}
```
