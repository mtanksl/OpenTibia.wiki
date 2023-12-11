# Introduction

Edit the `\mtanksl.OpenTibia.GameData\data\server\config.lua` file to configure which database to use and to configure the login and game server's binding port.

The server IP, port and world's name are set in the database's `Worlds` table.

# Example

```lua
server = {
	login = {
		...
		port = 7171
	},
	game = {
		...
		port = 7172,
		maxplayers = 1000
	},		
	...
}
```