## Aim
Have a way to create dummy states for testing.

Currently you have to go through the motions of joining everyone when you want to test if you are handling the information coming back. Ideally you could just create the state that you like through a web interface.

## Implementation Possibilites

Web Page interface - one massive form allowing you to set up a game state.

Information needed - 
- gameRef
  - gamePhase
  - Players
    - playerRef
    - playerName
    - alignment
    - character
    - ready
    - prevGov
    - proposedChancellor
    - voteCast
  - policyDeck
  - policyDiscardPile
  - policyHand
  - voteFailTrack
  - policyTrackFacist
  - policyTrackLiberal
  - powerTarget


Either
1) This can be processed and spat back to clients for testing
2) This can be implanted as the running game state

ONLY problem 2) - it it doesn't have a websocket connection then the operations won't work

**NB** what to do about private information