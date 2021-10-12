The plugin itself is only a translator between the StreamDeck Events and TouchPortal Events, specified in the Elgato SDK and this document.

### Protocol

The GoXLR protocol is quite simple, it does connect to a websocket server on path `ws://<ipAddress>:6805/?GOXLRApp`, and sends simple json objects. <br />
Almost everything is from the SDK, the only things that are GoXLR specific, is the action id's and payloads.

Because the GoXLR connects to the server, you can have only one of them running on a single port. If you want more than one application to be connected, you will need a proxy/hub application to reroute to different ports _(ports not possible to change in the official plugin)_.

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
#### Response (after 0.17)
```json
{
  "action":"com.tchelicon.goxlr.profilechange",
  "context":"string value",
  "event":"sendToPropertyInspector",
  "payload":{
    "Profiles":["Default - Red", "Default - Teal Blue", "Default - Vaporwave"]
  }
}
```
#### Response (before 0.17)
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