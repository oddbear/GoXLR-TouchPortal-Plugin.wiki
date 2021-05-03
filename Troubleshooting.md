## Simple: Turn it off and on again

The simplest troubleshooting is to just do these steps in **this order**:

1. Check the configuration in the GoXLR App: `System -> Global Setting -> Connect/Reconnect to Streamdeck App`.
> - Should either be unchecked `Streamdeck on Non-GoXLR PC` (if on same PC)
> - or IP Address should be set to correct PC.
2. Exit TouchPortal
3. Start TouchPortal again
4. Exit the GoXLR App
5. Start the GoXLR App again

***

TODO... write more about how to check for issues (more advanced):

***

1. Is dotnet installed correctly (Windows)?
> From `cmd.exe`, run `dotnet --list-runtimes`. <br />
> For plugin: It should say `Microsoft.NETCore.App 5.0.0` or a higher number than `5.0.0`. <br />
> For tooling: It should say `Microsoft.WindowsDesktop.App 5.0.0` or a higher number than `5.0.0`. 

2. The GoXLR app cannot connect to the plugin.
> - StreamDeck plugin is runnong? Powershell script... check etc.
> - Firewall issue?

Is the Port open?

Is the process running?

Firewall

...
