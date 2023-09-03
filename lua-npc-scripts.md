# Introduction

You can use Lua scripts to extend any funcionality you want.

# Example

Let's attach a new `Behaviour` to all the npcs.

```c#
public class NpcScript : GameObjectScript<string, Npc>
{
    public override string Key
    {
        get
        {
            return "";
        }
    }

    public override void Start(Npc npc)
    {
        Context.Server.GameObjectComponents.AddComponent(npc, new NpcThinkBehaviour(new ScriptingConversationStrategy("default.lua"), new RandomWalkStrategy(2) ) );
    }

    public override void Stop(Npc npc)
    {

    }
}
```

The `ScriptingConversationStrategy` than loads `\data\lib\lib.lua`, `\data\npcs\lib\lib.lua` and `\data\npcs\scripts\default.lua` files.

```lua
local say = topic:new()
say:add("name", "My name is {npcname}.")

local handler = npchandler:new( {
    greet = "Hello {playername}.",
    busy = "I'll talk to you soon {playername}.",
    say = say,
    farewell = "Bye {playername}.",
    dismiss = "Bye."
} )

function shouldgreet(npc, player, message) return handler:shouldgreet(npc, player, message) end
function shouldfarewell(npc, player, message) return handler:shouldfarewell(npc, player, message) end
function ongreet(npc, player) handler:ongreet(npc, player) end
function onbusy(npc, player) handler:onbusy(npc, player) end
function onsay(npc, player, message) handler:onsay(npc, player, message) end
function onfarewell(npc, player) handler:onfarewell(npc, player) end
function ondismiss(npc, player) handler:ondismiss(npc, player) end
```