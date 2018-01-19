# Client -> Server Events

Use ws.emit(<eventName>, dataObject) to make changes on the server end.

- [createGame](https://github.com/Marcamillian/WebSocketGameSessions/wiki/createGame)
- joinGame
- getGameState
- leaveGame
- ready
- selectPlayer
- vote
- policyDiscard

# Server -> Client Events

These events are sent back to the client after a call has been made.
To catch these events use ws.on(<eventName>, dataObject)

- updateGameState
- [gameCreated](https://github.com/Marcamillian/WebSocketGameSessions/wiki/gameCreated)
- sendGameState
- gameJoined
- gameLeft
- playerSelected
- voteRegistered
- policyDiscarded

## Error messages
If the action requested fails the data object sent back will take the format of

`{result: "failed",type: <emittedEventName>,message: <String describing the error>}`
