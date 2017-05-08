## First step
___
In your favorite C# IDE, add the reference to 
    `ManiaNextControl.dll`
and
    `ManiaNextXMLRPC.dll`

## Base plugin
___
To create a simple plugin that will say Hello world on the console:
```C#
using ManiaNextControl.Plugin;
using ManiaNextControl.Debug;

namespace Author.PluginPack
{
	public class MyPlugin : CPlugin
	{
		// Asynchronous init
		public override async Task Init()
		{
			// Set up the base functions for the plugin
			await base.Init();

			// Say "Hello world!" to the console output
			CDebug.Log("Hello world!");
		}		
	}
}
```
Now, if a server is added and loaded to the controller, you can send him a HelloWorld too.

Warning! for function `CPlugin.OnServerAdded(string)` the string argument can be wrong! Because we aren't connected to the server yet, we just may know his login, but it could be another one; but if you try to get the server by using `CManiaNextControl.XmlRPC_Clients[serverLogin]` it will still work even after loading! (Just don't keep the serverLogin in a permanant variable that will never change.)

```C#
public override Task OnServerAdded(string serverLogin)
{
	CDebug.Log("Server added!");

	return Task.CompletedTask;
}

public override async Task OnServerLoaded(string serverLogin)
{
	var server = CManiaNextControl.XmlRPC_Clients[serverLogin];

	// We get the server name by using the 'ServerInfo' (type of 'CServerInfo') variable.
	await server.Events.ChatSendServerMessage($"Hello {server.ServerInfo.Name}!");
}
```