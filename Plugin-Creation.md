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
	public class MyPlugin : Plugin
	{
		public override Task Init()
		{
			// Set up the base functionnalities for the plugin*
			await base.Init();

			// Say "Hello world!" to the console output
			CDebug.Log("Hello world!");
		}		
	}
}```