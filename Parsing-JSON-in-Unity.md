Just a quick note here on what I found out about parsing the JSON by playing with the NetworkManager.cs file. It probably makes little to no sense but I think I've got my head round it


To test the ability to parse the JSON I made this string 

```
private string gameStateString = "{\"players\":[{\"playerName\":\"Ca2\",\"president\":true,\"chancellor\":false,\"ready\":true,\"prevGov\":false,\"proposedChancellor\":false},{\"playerName\":\"Ca1\",\"president\":false,\"chancellor\":false,\"ready\":true,\"prevGov\":false,\"proposedChancellor\":true},{\"playerName\":\"Cr2\",\"president\":false,\"chancellor\":false,\"ready\":true,\"prevGov\":false,\"proposedChancellor\":false},{\"playerName\":\"Cr1\",\"president\":false,\"chancellor\":false,\"ready\":true,\"prevGov\":false,\"proposedChancellor\":false},{\"playerName\":\"F\",\"president\":false,\"chancellor\":false,\"ready\":true,\"prevGov\":false,\"proposedChancellor\":false}],\"gamePhase\":\"election\",\"voteFailTrack\":[false,false,false],\"policyTrackFascist\":[false,false,false,false,false,false],\"policyTrackLiberal\":[false,false,false,false,false]}";
```

Then set up these two classes (one for the gameState and one for the player object that is contained in the players array)

```
[Serializable]
public class GameStateJSON
{
	public string gamePhase;
	public MyPlayerJSON[] players;
	public Boolean[] voteFailTrack;
	public Boolean[] policyTrackFascist;
	public Boolean[] policyTrackLiberal;

	public static GameStateJSON CreateFromJSON(string data)
	{
		return JsonUtility.FromJson<GameStateJSON> (data);
	}

}

[Serializable]
public class MyPlayerJSON
{
	public string playerName;
	public Boolean president;
	public Boolean chancellor;
	public Boolean ready;
	public Boolean prevGov;
	public Boolean proposedChancellor;
	public Boolean voteCast;

	public static MyPlayerJSON CreateFromJSON(string data)
	{
		return JsonUtility.FromJson<MyPlayerJSON> (data);
	}
}
```

Then I called 
```
GameStateJSON testGameState = GameStateJSON.CreateFromJSON (gameStateString);
```

Inside the OnPlay function so that it triggers when the player joins the server I could inspect the object and the object seemed to be working correctly.
(To look at the object I was using the MonoDevelop debugger mentioned here -[https://unity3d.com/learn/tutorials/topics/scripting/monodevelops-debugger](https://unity3d.com/learn/tutorials/topics/scripting/monodevelops-debugger))

To use with the response from the server you would have to write (at least) one other class depending on what the JSON string is that comes with the event.

From here ([https://github.com/Marcamillian/WebSocketGameSessions/wiki/updateGameState](https://github.com/Marcamillian/WebSocketGameSessions/wiki/updateGameState)) I'm unsure if the string you are handling is

**a)** The data object (needing a class that assigns gameRef:String , gameState:GameStateJSON and privateInfo:PrivateInfoJSON

or 

**b)** The EventObject (needing a class that assigns result:String, type:String and data:(Some data object)



NB - The string containing the full string for scenario a) Should be this (although you might need to add in the escape characters \ before " in the string to set it as a variable like I did with the string at the top of this article)
```
"{"gameRef":"06lt","gameState":{"players":[{"playerName":"Ca2","president":true,"chancellor":false,"ready":true,"prevGov":false,"proposedChancellor":false},{"playerName":"Ca1","president":false,"chancellor":false,"ready":true,"prevGov":false,"proposedChancellor":true},{"playerName":"Cr2","president":false,"chancellor":false,"ready":true,"prevGov":false,"proposedChancellor":false},{"playerName":"Cr1","president":false,"chancellor":false,"ready":true,"prevGov":false,"proposedChancellor":false},{"playerName":"F","president":false,"chancellor":false,"ready":true,"prevGov":false,"proposedChancellor":false}],"gamePhase":"election","voteFailTrack":[false,false,false],"policyTrackFascist":[false,false,false,false,false,false],"policyTrackLiberal":[false,false,false,false,false]},"privateInfo":{"playerName":"Cr1","character":"fascist","alignment":"fascist","teamMates":["Ca1","Cr1"]}}"
```

---









# === Update 02/03/18 === #




To handle the whole string coming from the event I chad to create a couple of extra classes
- EventResponseJSON - To handle the top level response containing the result, type and data objects
- EventDataJSON - To handle the data object referenced above. This could contain gameState/PrivateInfo/GameRef OR internalError/ErrorMessage if the call failed. The game values will be undefined if it fails and via versa
- PrivateInfoJSON - To handle the information that is only sent for the clients eyes (role info etc.)

My thinking was that once you have this object you can check to see
- if the "result" was OK - then access the game values
- if the "result" was failed you can print out the error messages

## New Classes
```
[Serializable]
public class PrivateInfoJSON
{
	public string playerName;
	public string character;
	public string alignment;
	public string[] teamMates;
	public string[] policyHand;

	public static PrivateInfoJSON CreateFromJSON(string data)
	{
		return JsonUtility.FromJson<PrivateInfoJSON> (data);
	}
}

[Serializable]
public class EventResponseJSON
{
	public string result;
	public string type;
	public EventDataJSON data;

	public static EventResponseJSON CreateFromJSON(string data)
	{
		return JsonUtility.FromJson<EventResponseJSON>(data);
	}
}

[Serializable]
public class EventDataJSON
{
	public string gameRef;
	public GameStateJSON gameState;
	public PrivateInfoJSON privateInfo;
	public string errorMessage;
	public string internalMessage;

	public static EventDataJSON CreateFromJSON(string data)
	{
		return JsonUtility.FromJson<EventDataJSON> (data);
	}
}

```

## Implementing call

The call to grab the object should be like this - 
```
EventResponseJSON testEventResponse = EventResponseJSON.CreateFromJSON(eventString);
```

## Test String

This was the test string that I was using - (I found out how to do multi-line - you can use + at the end and then go to next line)
```
private string eventString = "{" +
		"\"result\":\"OK\"," +
		"\"type\": \"updateGameState\"," +
		"\"data\":{" +
			"\"gameRef\":\"06lt\","+
			"\"gameState\":{"+
				"\"players\":[" +
					"{\"playerName\":\"Ca2\",\"president\":true,\"chancellor\":false,\"ready\":true,\"prevGov\":false,\"proposedChancellor\":false}," +
					"{\"playerName\":\"Ca1\",\"president\":false,\"chancellor\":false,\"ready\":true,\"prevGov\":false,\"proposedChancellor\":true}," +
					"{\"playerName\":\"Cr2\",\"president\":false,\"chancellor\":false,\"ready\":true,\"prevGov\":false,\"proposedChancellor\":false}," +
					"{\"playerName\":\"Cr1\",\"president\":false,\"chancellor\":false,\"ready\":true,\"prevGov\":false,\"proposedChancellor\":false}," +
					"{\"playerName\":\"F\",\"president\":false,\"chancellor\":false,\"ready\":true,\"prevGov\":false,\"proposedChancellor\":false}" +
				"]," +
				"\"gamePhase\":\"election\"," +
				"\"voteFailTrack\":[false,false,false]," +
				"\"policyTrackFascist\":[false,false,false,false,false,false]," +
				"\"policyTrackLiberal\":[false,false,false,false,false]" +
			"},"+
			"\"privateInfo\":{"+
				"\"playerName\":\"Ca1\","+
				"\"character\":\"Hitler\"," +
				"\"alignment\":\"Fascist\"," +
				"\"teamMates\":[\"Ca2\"]," +
				"\"policyHand\":[\"liberal\", \"fascist\"]" +
			"}" +
		"}" +
	"}";
```



