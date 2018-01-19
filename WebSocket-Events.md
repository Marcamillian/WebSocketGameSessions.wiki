# Client -> Server Events

Use ws.emit(\<eventName\>, dataObject) to make changes on the server end.

- [createGame](https://github.com/Marcamillian/WebSocketGameSessions/wiki/createGame)
- [joinGame](https://github.com/Marcamillian/WebSocketGameSessions/wiki/joinGame)
- getGameState
- [leaveGame](https://github.com/Marcamillian/WebSocketGameSessions/wiki/leaveGame)
- [readyUp](https://github.com/Marcamillian/WebSocketGameSessions/wiki/readyUp)
- [selectPlayer](https://github.com/Marcamillian/WebSocketGameSessions/wiki/selectPlayer)
- [castVote](https://github.com/Marcamillian/WebSocketGameSessions/wiki/castVote)
- [discardPolicy](https://github.com/Marcamillian/WebSocketGameSessions/wiki/discardPolicy)

# Server -> Client Events

These events are sent back to the client after a call has been made.
To catch these events use ws.on(\<eventName\>, dataObject)

- updateGameState
- [gameCreated](https://github.com/Marcamillian/WebSocketGameSessions/wiki/gameCreated)
- sendGameState
- [gameJoined](https://github.com/Marcamillian/WebSocketGameSessions/wiki/gameJoined)
- [gameLeft](https://github.com/Marcamillian/WebSocketGameSessions/wiki/gameLeft)
- [playerSelected](https://github.com/Marcamillian/WebSocketGameSessions/wiki/playerSelected)
- [voteRegistered](https://github.com/Marcamillian/WebSocketGameSessions/wiki/voteRegistered)
- [policyDiscarded](https://github.com/Marcamillian/WebSocketGameSessions/wiki/policyDiscarded)

## Error messages
If the action requested fails the data object sent back will take the format of

`{result: "failed",type: <emittedEventName>,message: <String describing the error>}`
