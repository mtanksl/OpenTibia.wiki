# How to debug .lua scripts

1. Download [ZeroBrane Studio IDE](https://studio.zerobrane.com).
1. Launch the IDE.
1. Click `Menu > Edit > Preferences > Settings: User`.
1. Add a line with `editor.autoactivate = true`.
1. Relaunch the IDE.
1. Click `Menu > Project > Start Debugger Server`.
1. Click `Menu > Project > Project Directory > Start Debugger Server > Choose...` and select `\mtanksl.OpenTibia.GameData\data\`.
1. Open `\plugins\npcs\lib.lua` in the project window, for example.
1. Insert the function `debugger.start()` inside the function `npchandler:onsay(npc, player, message)`, for example.
1. Add breakpoints.
1. Run the server.
1. Talk to some NPC. 
1. The breakpoint will be hit, press F10 to step into, Shift + F10 to step over, Ctrl + F10 to step out and F5 to continue debugging.
1. Now go have some fun!