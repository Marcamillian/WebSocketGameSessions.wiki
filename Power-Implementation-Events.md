In order to progress the game through the power gamePhase the client acting as the president is required to send the following to the server.

# top-3-cards

| Heading | Details |
|:--:|:--:| 
| Information Sent | In the president clients [privateInfo](https://github.com/Marcamillian/WebSocketGameSessions/wiki/privateInfo) will include an attribute "topPolicyCards" containing an array of strings to show the next 3 policy cards |
| Events required to progress| The president must send a [readyUp](https://github.com/Marcamillian/WebSocketGameSessions/wiki/readyUp) event to acknowledge that they have seen the top three cards |

# kill

| Heading | Details |
|:--:|:--:| 
| Information Sent | none |
| Events required to progress|  |

# investigate

| Heading | Details |
|:--:|:--:| 
| Information Sent | none |
| Events required to progress|   |

# special-election

| Heading | Details |
|:--:|:--:| 
| Information Sent | none |
| Events required to progress|   |