## Purpose
Object describing all of the public information in the game. Display various parts of this to the player.

```
{
    gamePhase: String,
    players: Array[PlayerObject],
    voteFailTrack: Array[Boolean],
    policyTrackFascist: Array[Boolean],
    policyTrackLiberal: Array[Boolean],
    powerActive: String,
    postSpecialPresident: String
}
```

**gamePhase**: A string describing what phase the game is in values can be
- "lobby" - players still joining
- "proposal" - A chancellor being picked
- "election" - Players voting on the proposed government
- "legislative" - Government are selecting poilicies
- "power" - there is a power being enacted after a policy reveal
- "endgame" - the game has ended


**players** : An array of playerObjects described more fully [here](https://github.com/Marcamillian/WebSocketGameSessions/wiki/playerObject)


**voteFailTrack**: An array to show how many times the government has failed to be voted in - e.g. [true, false, false]


**policyTrackFascist / policyTrackLiberal** - both tracks of different length (depending on number of players) representing the policies that have been passed on either side.


** powerActive ** - A string representing the power that is active if in the power phase. The Strings for the powers are as follows
- "no-power" - no power is active
- "top-3-cards" - president gets to look at the top 3 cards of the policy deck
- "kill" - president gets to kill one of the players
- "investigate" - president gets to select a player to look at their alignment
- "special-election" - president gets to select a player to be president in the next round (presidency returning to order after the special president)

More information about how to implement powers is [here](https://github.com/Marcamillian/WebSocketGameSessions/wiki/powerImplementation)
