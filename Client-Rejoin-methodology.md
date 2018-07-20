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

Previously (on web) users could navigate away from the page (accidentally or purposely) and they could rejoin to the same game.

# Previous methodology

Previously this was achieved through using express sessions when the client -> server communication was over HTTP requests.

On the 'login' endpoint
  - an id is generated
  - check if the session attached to the request object has an Id
    - NO
      - set the userId on the request session
      - send a response back to tell them this
    - YES
      - try to get the gameState from the stateManager using the UserID (error if there is a problem)
      - send a response to the player to tell them that they are in a game

```
app.post('/login', (req, res)=>{
    // "Log in" user and set userId to session
    const id= uuid.v4();

    if (!req.session.userId){
        req.session.userId = id; // if there is already a session under that user
        res.send({result:"OK", message: 'Session updated '})
    } else {
        // get the game that they are in
        let gameRef = stateManager.getGameForPlayer(req.session.userID)
        res.send({result:"OK", message: "You are already in a game"})
    } 
    
})

```

# Changes

Since switching to socket.io the client -> server communication is handled by websockets only. This means that the request object is not available on the connect event (also - there isn't necessarily a http session created on the server end).

# Solution

Will need to use a library such as https://www.npmjs.com/package/session.socket.io in order to achieve the same