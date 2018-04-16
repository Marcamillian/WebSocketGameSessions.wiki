## Inbuilt websockets

- In server/app.js

```
wss.on('connection', (ws, req)=>{ 
  ws.userId = req.session.userId    // adding the userID to the websocket you can get to
  ...
``` 

It was the req object that was persistent between refreshes of the page

```
  let gameRef = stateManager.getGameForPlayer(ws.userId)
  if(gameRef != undefined) wss.broadcast(gameRef)
```

Use the persistent userId to see if that player is in a game. If they are - broadcast to them


## Solution for socket.io

- see if the req object exists in socket.io _ NEED SESSIONS FROM EXPRESS - might need a library