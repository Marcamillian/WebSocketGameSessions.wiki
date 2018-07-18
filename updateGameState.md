
# Purpose
Response from server to update client of the result of the leaveGame Request


| Info  | Value |
|:--:|:--:| 
| Event Name | "updateGameState" |
| EventObject | {result: "OK", type:"updateGameState", data: \<Object\>} |
| Responding To Request | Any request from any player that successfully changes gameState |

## Data Object
`"data" : { gameRef: String, gameState: <Object>, privateInfo: <Object> }`

gameRef: 4 character alphanumeric String to identify the game on either end

[gameState](https://github.com/Marcamillian/WebSocketGameSessions/wiki/gameState): Object containing all of the public information about the game

[privateInfo](https://github.com/Marcamillian/WebSocketGameSessions/wiki/privateInfo): Object containing all of the private information the player needs (alignment / character /policy draw in legislative session)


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
      "voteCast": Boolean/undefined,
      "alive": Boolean
    }],
    "voteFailTrack": Array[Boolean],
    "policyTrackFascist": Array[Boolean],
    "policyTrackLiberal":Array[Boolean]
  };
  "privateInfo":{
    "playerName": String,
    "character": String(liberal/fascist/hitler),
    "alignment": String (liberal/fascist)
    ** "teamMates": Array[String],
    ** "policyHand": Array[String (liberal/fascist)]
  }
}
```
