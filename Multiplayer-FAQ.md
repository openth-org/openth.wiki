Short answers to what new players ask most. The full guide is [How to play](https://github.com/openth-org/openth/blob/master/docs/multiplayer/PLAYING.md).

## Getting started

**What do I need?**
A 64-bit Windows or Linux computer, or a Mac with Apple silicon (M1 or later) on macOS 26 or newer; your own copy of Theme Hospital; and OpenTH from [openth.org/download](https://openth.org/download). All three systems play together.

**Do I have to buy Theme Hospital?**
Yes. OpenTH uses the graphics, sounds and levels of your own copy, which is not included and must not be shared. GOG, Steam, the EA app and the old CD all work, and players with different editions play together. It must be the full game: the free demo is not enough for multiplayer.

**Is OpenTH free?**
Yes, and it stays free. Donations pay for the servers but buy nothing in the game: see [openth.org/donations](https://openth.org/donations).

**Which server should I pick?**
**EU1** (Europe) and **US1** (North America) run the stable release; **EU2** runs the newest test build. Pick the one nearest to you and your friends. [openth.org/play](https://openth.org/play) shows which are online.

**Can I play with people who use another game language?**
Yes. Everybody sees the game in their own language.

## Connecting

**It says my version is different.**
Everybody in a game needs the same version, and a server only lets in the one it runs. Click **Get the server's version of the game**: your game downloads it, restarts and connects again by itself. If you already downloaded that version once, the game switches to it by itself.

**I cannot connect at all.**
Check that the server is online on [openth.org/play](https://openth.org/play) and that the address is right (the server buttons fill it in). The game talks to the server on port **47800** (TCP); some school and office networks block it, and then a home network or a phone hotspot works. If it still fails, tell us on [Discord](https://openth.org/discord).

**My connection dropped in the middle of a game.**
Join the same room again under the same name: you are back in your own hospital at once. Until then a bot looks after your hospital under your name (your [assistant](Bots-and-assistants#assistants), if you have one).

## Playing

**How do I play together instead of against each other?**
In the room, each player has a **colour** (the hospital) and a **team** (who wins together). The same team is co-op; different teams race each other. The same colour builds one hospital together. See [Playing online](Playing-online).

**We are not enough players.**
The host can click an empty place to add a [bot](Bots-and-assistants), or press **Start game** with places still empty (two players or more).

**Can somebody join a game that has already started?**
Yes, on all of OpenTH's servers. The room list shows a running game with its free places; joining one takes over a bot's hospital or the hospital of a player who left.

**How do I save and go on later?**
**File > Save** saves on every player's computer at once, and the game saves itself at the end of every month. To go on, the host clicks **Load MP game** under **Start new game** in the room list. Everybody gets their hospital back if they use the same name as before, and you can add an assistant as in a new game. (The normal Load menu does not show multiplayer saves.)

**The adviser said the game got out of sync and was recovered.**
That is the server repairing a game whose computers drifted apart: everybody loads the server's copy and plays on, and people may jump a little. Please still tell us when it happens, with the time and the room name.

**Is the room password safe?**
Passwords and game traffic are not encrypted yet, so do not use a password you use anywhere else.

## Help and more

**Where do I report a bug?**
On [Discord](https://openth.org/discord), or with the [bug form on GitHub](https://github.com/openth-org/openth/issues/new/choose). Say which server, the room name, roughly when it happened and what you were doing, and attach the newest file from the game's `Logs` folder: on Windows in `%APPDATA%\CorsixTH` (or next to `OpenTH.exe` if `config.txt` is there), on a Mac in `~/.config/CorsixTH`, on Linux in the `OpenTH` folder.

**Does single player still work?**
Yes, it is CorsixTH's single player. CorsixTH's wiki covers it; see [Single player on the home page](Home#single-player).

**Can I run my own server?**
Yes, and a public server on your own machine is very welcome. The [server guide](https://github.com/openth-org/openth/blob/master/docs/multiplayer/SERVER-SETUP.md) explains the setup; ask on [Discord](https://openth.org/discord) and we will help.
