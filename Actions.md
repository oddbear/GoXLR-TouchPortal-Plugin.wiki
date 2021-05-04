An Action is used in TouchPortal to define a button on the iOS or Android device.<br />
On press, the action will execute.

There are two things the official StreamDeck plugin can do today (and we are limited to fallow):
* Update profiles
* Update the routing table

There are two categories of actions in this plugin.

* GoXLR Single
  * All manual, ex profile names must be written in manually.
  * List of profiles are not dynamically updated
  * Will use a default rule for a single GoXLR App.
* GoXLR Multiple
  * Supports multiple GoXLR App in the same plugin (multi PC setup).
  * When you select a connected PC, the list of profiles are updated.

[[images/tp-client-list.png]]