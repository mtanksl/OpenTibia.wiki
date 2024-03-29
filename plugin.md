# Introduction

Some command handlers and some event handlers have support for `Plugins`.

# Example 1

Let's configure a new lua script handler for when the player uses the item 1740 (chest). Open `\mtanksl.OpenTibia.GameData\data\plugins\config.lua`.

```lua
plugins = {
	actions = {
		{ type = "PlayerUseItem", opentibiaid = 1740, filename = "use.lua" },
		...
	},
	...
}
```

And then open `\mtanksl.OpenTibia.GameData\data\plugins\actions\use.lua`.

```lua
function onuseitem(player, item)
	print("Player " .. player.Name .. " used item " .. item.Id)
	return false
end
```

# Example 2

Let's configure a new lua script handler for when the player uses the item 1740 (chest) using self registration. Create a new file at `\mtanksl.OpenTibia.GameData\data\plugins\scripts\[file].lua` with the code (replace `[file]` with a file name).

```lua
registeractionsplayeruseitem(1740, function(player, item)
	print("Player " .. player.Name .. " used item " .. item.Id)
	return false
end)
```