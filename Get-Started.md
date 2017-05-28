## Installation and configuration of MNC-Next
TODO
## Configuration of a server
___
Create a config for your server, it should be named `<serverlogin>.conf` where '<serverlogin>' is the login of your server, and it should be in the folder `NextControlPath/configs/`!

A .conf file should look like that (it's a XML file!)
```XML
<serverconfig>
	<!-- If enabled, the controller will automatically connect to this server on start -->
	<Enabled>1</Enabled>

	<SuperAdminLogin>SuperAdmin</SuperAdminLogin>
	<SuperAdminPassword>SuperAdmin</SuperAdminPassword>
	<Port>5001</Port>
	
	<pluginconfig>
	
	</pluginconfig>
</serverconfig>
```