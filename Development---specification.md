The plugin itself is only a translator between the StreamDeck Events and TouchPortal Events, specified in the Elgato SDK and this document.

### Protocol

The GoXLR protocol is quite simple, it does connect to a websocket on path `ws://<ipAddress>:6805/?GOXLRApp`, and sends simple json objects. <br />
Almost everything is from the SDK, the only things that are GoXLR specific, is the action id's and payloads.

### Json Documents
A good place to start is looking into the [Elgato StreamDeck SDK documentation](https://developer.elgato.com/documentation/stream-deck/sdk/events-received/). There you will find the documentation for the json documents.

### Get profile names

#### Request
```json
{
  "action":"com.tchelicon.goxlr.profilechange",
  "context":"string value",
  "event":"propertyInspectorDidAppear"
}
```
#### Response
```json
{
  "action":"com.tchelicon.goXLR.ChangeProfile",
  "context":"string value",
  "event":"sendToPropertyInspector",
  "payload":{
    "Profiles":["Default - Red", "Default - Teal Blue", "Default - Vaporwave"]
  }
}
```

Profiles: List of all the profiles you can select.

### Set profile

#### Request
```json
{
  "action":"com.tchelicon.goxlr.profilechange",
  "event":"keyUp",
  "payload":{
    "settings":{
      "SelectedProfile":"Default - Red"
    }
  }
}
```
no response

### Set Routing

#### Request
```json
{
  "action":"com.tchelicon.goxlr.routingtable",
  "event":"keyUp",
  "payload":{
    "settings":{
      "RoutingAction":"Toggle",
      "RoutingInput":"Music",
      "RoutingOutput":"Line Out"
    }
  }
}
```

RoutingAction: "Turn On", "Turn Off", "Toggle"<br />
RoutingInput: "Mic", "Chat", "Music", "Game", "Console", "Line In", "System", "Samples"<br />
RoutingOutput: "Headphones", "Broadcast Mix", "Line Out", "Chat Mic", "Sampler"

no response