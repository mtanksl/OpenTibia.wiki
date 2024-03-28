# Introduction

Edit the `\mtanksl.OpenTibia.GameData\data\server\config.lua` file to set the database type to `memory`. Then set the source file location.

# Example

```lua
server = {
	...
	database = {
		type = "memory",
		...
	}
}
```