There are two tools that has been made to make development simpler _(Windows only)_. <br />
These tools can be used by anyone to either simulate a GoXLR App, or simulate a plugin for the GoXLR App.

You should be able to find the [download](https://github.com/oddbear/GoXLR-TouchPortal-Plugin/releases) under the latest release.<br />
The tools need [.NET Desktop Runtime 5.0.0](https://dotnet.microsoft.com/download/dotnet/5.0) or higher to work.

### GoXLR Simulator
Can connect to a plugin, and logs the requests for route or profile change by TouchPortal.<br />
[[images/goxlr-smulator.png]]

### Plugin Simulator
Can simulate the plugin, by requesting changes to the GoXLR App (or simulator).<br />
[[images/goxlr-desktop.png]]

### But why does this exist?
* It helps for developers, also for other projects than this.
* Debugging = plugin restarts... the GoXLR App does not like that.
* Can be used for troubleshooting.
* Nice tool to simulate things like multi PC setups.