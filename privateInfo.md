## Purpose

Hold all of the private information that should only be shown to the player.

```
{
    playerName: String,
    character: String,
    alignment: String,
    teamMates: Array[String],
    policyHand: Array[String]
}
```

**playerName**- String to show the player they joined the game with

**character**- String indicating the character they have "liberal"/"fascist"/"hitler"

**alignment**- String indicating the players alignment "liberal"/"fascist"

**teamMates**- [ONLY PRESENT WHEN SENT TO FASCISTS] - An array of the other fascists on the team

**policyHand**- [ONLY PRESENT WHEN YOU ARE SUPPOSED TO BE DECIDING ON THE POLICY TO DISCARD] - An array of Strings to indicate what cards are in the 3 policies draw in the legislative session e.g. ["fascist", "liberal", "liberal"]
