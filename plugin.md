# Introduction

Some command handlers have support for `Plugins`.

# Example

Let's configure a new lua script handler for when the player uses the item 1740 (chest). Open `\data\plugins\config.lua`.

```lua
plugins = {
	actions = {
		{ type = "PlayerUseItem", opentibiaid = 1740, filename = "use.lua" },
		...
	},
	...
}
```

And then open `\data\plugins\actions\use.lua`.

```lua
function onuseitem(player, item)
	print("Player " .. player.Name .. " used item " .. item.Id)
	return false
end
```