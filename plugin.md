# Introduction

Some command handlers and some event handlers have support for `Plugins`.

# Example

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