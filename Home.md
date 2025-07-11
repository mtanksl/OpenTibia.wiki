# Configuration

See [Config.lua](https://github.com/mtanksl/OpenTibia/wiki/config) to configure which client protocol to use, which database to use and to configure the login and game binding ports.

You can use [Sqlite database](https://github.com/mtanksl/OpenTibia/wiki/sqlite-database), [MySQL database](https://github.com/mtanksl/OpenTibia/wiki/mysql-database), [MSSQL database](https://github.com/mtanksl/OpenTibia/wiki/mssql-database), [PostgreSQL database](https://github.com/mtanksl/OpenTibia/wiki/postgresql-database), [Oracle database](https://github.com/mtanksl/OpenTibia/wiki/oracle-database) or [InMemory database](https://github.com/mtanksl/OpenTibia/wiki/inmemory-database) for test purposes.

# What is done?

A lot of the elementary stuff is implemented, such as Tibia and Open Tibia's file format interpreters (.dat, .otb, .otbm, .pic, .spr), TCP socket management for login and game servers, packets and communication protocol (with RSA, Xtea, Adler32), task scheduler thread, main game dispatcher thread, the base objects, the base structures, etc. 

I implemented the base Tibia's game mechanics on top of that. Controlling the character (walking, turning, changing outfit, etc), interacting with other players (say, whisper, yell, direct chat, channels, private channel, rule violation channel, etc), interacting with the game world (look item, move item, rotate item, use item, use item with creature, use item with item, etc).

And on top of that, basic game actions, like, [gamemaster in-game commands](https://github.com/mtanksl/OpenTibia/wiki/command-list), [player in-game commands](https://github.com/mtanksl/OpenTibia/wiki/player-command-list), [spells](https://github.com/mtanksl/OpenTibia/wiki/spells-list), [runes](https://github.com/mtanksl/OpenTibia/wiki/runes-list), tools, etc.

But there is still some minor things to be done. See [TODO.md](https://github.com/mtanksl/OpenTibia/blob/master/TODO.md) for more info.

# How it works?

The server architecture is the following: 

*Packets* are the primary unity. *Incoming packets* wrap the intent of the client and *[Outgoing packets](https://github.com/mtanksl/OpenTibia/wiki/outgoing-packet)* wrap all the information of a server change that the client needs to receive in order to keep in sync. 

*[Commands](https://github.com/mtanksl/OpenTibia/wiki/command)* abstract away how and which clients needs to receive this information. 

Commands can be intercepted and changed as they pass through a *[Pipeline](https://github.com/mtanksl/OpenTibia/wiki/pipeline)* of *[Command Handlers](https://github.com/mtanksl/OpenTibia/wiki/command-handler)* before executing. 

Before starting the server, all the classes that implement *[Script](https://github.com/mtanksl/OpenTibia/wiki/script)* are loaded. This is when the pipeline order is set.

Commands may generate *events*, which can be listened by *[Event Handlers](https://github.com/mtanksl/OpenTibia/wiki/event-handler)*. 

Some command handlers and some event handlers have support for *[Plugins](https://github.com/mtanksl/OpenTibia/wiki/plugin)*.

Every game object (item, monster, NPC and player) can have some *[Behaviour](https://github.com/mtanksl/OpenTibia/wiki/behaviour)* attached to it. Behaviour is like Unity's Component. 

Behaviours can be attached during game object creation, using *[GameObjectScript](https://github.com/mtanksl/OpenTibia/wiki/gameObjectScript)*.

[*Promises*](https://github.com/mtanksl/OpenTibia/wiki/promise) are used to represent asynchronous operation.

# Lua scripts

You can use Lua scripts to extend any funcionality you want. See [NPC scripts](https://github.com/mtanksl/OpenTibia/wiki/lua-npc-scripts) for examples and [Lua 5.4](https://www.lua.org/manual/5.4) for the reference manual.

You can also add some breakpoints and debug those Lua scripts using the ZeroBrane Studio IDE. See [How to debug scripts](https://github.com/mtanksl/OpenTibia/wiki/lua-how-to-debug) and [How to add autocomplete](https://github.com/mtanksl/OpenTibia/wiki/lua-how-to-add-autocomplete) for more info.

See [Function list](https://github.com/mtanksl/OpenTibia/wiki/lua-function-list) for all binding functions available.

# Support Us

If you enjoy using open source projects and would like to support our work, consider making a donation! Your contributions help us maintain and improve the project. You can support us by sending directly to the following address:

__Bitcoin (BTC) Address:__ bc1qc2p79gtjhnpff78su86u8vkynukt8pmfnr43lf

__Monero (XMR) Address:__ 87KefRhqaf72bYBUF3EsUjY89iVRH72GsRsEYZmKou9ZPFhGaGzc1E4URbCV9oxtdTYNcGXkhi9XsRhd2ywtt1bq7PoBfd4

Thank you for your support! Every contribution, no matter the size, makes a difference.