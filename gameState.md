## Purpose
Object describing all of the public information in the game. Display various parts of this to the player.

```
{
    gamePhase: String,
    players: Array[PlayerObject],
    voteFailTrack: Array[Boolean],
    policyTrackFascist: Array[Boolean],
    policyTrackLiberal: Array[Boolean]
}
```

*gamePhase*: A string describing what phase the game is in values can be
- "lobby" - players still joining
- "proposal" - A chancellor being picked
- "election" - Players voting on the proposed government
- "legislative" - Government are selecting poilicies
- "power" - there is a power being enacted after a policy reveal
- "endgame" - the game has ended

*players* : An array of playerObjects described more fully [here](https://github.com/Marcamillian/WebSocketGameSessions/wiki/playerObject)

*voteFailTrack*: An array to show how many times the government has failed to be voted in - e.g. [true, false, false]

*policyTrackFascist / policyTrackLiberal* - both tracks of different length (depending on number of players) representing the policies that have been passed on either side.