The server event triggered when a client has caused an update to the game state and sent to all clients connected to the game session with the same gameRef

| Info  | Value |
|:--:|:--:| 
| Event Name | "gameCreated" |
| EventObject | {result: "OK", type:"gameCreate", data: \<Object\>} |
| Responding To Request | Any request that changed the gameState |

## Event Object

### Success case data: \<Object\>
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
### gameState
The gameState object contains public information that all players will be able to see.

The **gameState.players** attribute contains an array with each entry describing a player in the game.
A majority of the values on the player object are Boolean values to identify if the player is president/ready etc.
One thing to note is that the **voteCast** value may be **True,False** or (if no vote has been cast) **undefined**

### PrivateInfo
When the object is sent - the sensitive information pertaining to the client that is connected is sent in this object.

In the definition above
- where values are in brackets '()' define the values that the String might be.
- Values with ** will only be attached to the object in the event of them being relevant to the gamePhase/player. e.g. The **teamMates** array with the names of your fascist team mates are only provided if you are a fascist && the **policyHand** array of the policies drawn are only provided its your turn to discard a policy



### Fail Case data: \<Object\>

