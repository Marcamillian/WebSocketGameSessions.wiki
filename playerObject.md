## Purpose

Object describing the public information about the players.

```
{
    playerName: String,
    president: Boolean,
    chancellor: Boolean,
    ready: Boolean,
    prevGov: Boolean,
    proposedChancellor: Boolean,
    voteCast: Boolean OR undefined,
    alive: Boolean
}
```

**playerName** - String showing the name the player joined with (unique in each game)

**president**: - Boolean saying if the player is active president

**chancellor** - Boolean saying if the player is active chancellor

**proposedChancellor** - Boolean saying if the player has been proposed as chancellor by the president

**ready** - Boolean saying if the player has readied up in the lobby

**prevGov** - Boolean saying if the player was in a previously successful government

**voteCast** - Boolean to show which way the player has voted true= Ja, false=Nein, undefined= not voted yet

**alive** - Boolean indicating whether the player is alive or not