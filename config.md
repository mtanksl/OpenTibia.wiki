# Introduction

Edit the `\mtanksl.OpenTibia.GameData\data\server\config.lua` file to configure which database to use and to configure the login and game binding port.

# To configure the binding port

```lua
server = {
	login = {
		...
		port = 7171,
		...
	},
	game = {
		...
		port = 7172,
		...
	},		
	...
}
```

# To configure the message of the day

Note: The message of the day is stored in database's `Motd` table.

```lua
server = {
	...
	motd = "MTOTS - An open Tibia server developed by mtanksl",
	...
}
```

# To configure the ip and port for external access

Note: The server IP, port and world's name are stored in database's `Worlds` table.

```lua
server = {
	...
	worlds = {
		["Cormaya"] = {
			ipaddress = "127.0.0.1",
			port = 7172
		}
	},
	...
}
```

# To enable the status protocol

```lua
server = {
	...
	info = {
		maxconnections = 1,
		port = 7173,
		public = {
			servername = "MTOTS",
			ipaddress = "",
			port = 7171,
			location = "",
			url = "",
			ownername = "",
			owneremail = "",
			mapname = "",
			mapauthor = ""
		}
	},
	...
}
```