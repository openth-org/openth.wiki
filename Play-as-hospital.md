A tool for developers and the curious: open a saved multiplayer game on your own and look at it from any hospital's side, a bot's too. You see that hospital as its player saw it: its rooms and staff, its money, its messages and countdowns. It is useful for finding out how a bot's hospital grew and what it did, for example to improve the bots' advice.

It works only in a saved game opened on its own, not while playing online, where every computer and the server go by each player's own hospital.

## How to use it

1. **Switch on the Debug menu.** Open `config.txt` in the game's settings folder (on Windows `%AppData%\CorsixTH`, on macOS and Linux `~/.config/CorsixTH`) and set `debug = true`. The next time the game starts, the menu bar at the top of the screen has **DEBUG** (and **CHEATS**).
2. **Open a saved multiplayer game.** Main menu, **Load game**, then the **Multiplayer** folder: it holds every multiplayer game saved on this computer, by File > Save or by the monthly autosave. Pick one.
3. **Choose a hospital.** **DEBUG > PLAY AS HOSPITAL** lists the game's hospitals, with a tick at the one you are looking at. Click another.

![DEBUG > PLAY AS HOSPITAL in a saved co-op game of Janos, Bot Agnes and Lena](images/play-as-menu.png)

The game closes the windows of the hospital you looked at before (staff, patients, rooms, reports), moves the camera to the chosen hospital and shows its messages and countdowns. The money at the bottom is now that hospital's.

![The same game seen from Bot Agnes's hospital](images/play-as-bot.png)

You can play on from there, save the game under a new name, or switch again at any time.

## Good to know

- Online, choosing a hospital only gets a "not while playing online" answer from the adviser.
- The list appears only in a game with more than one hospital (co-op and races); in a shared hospital or single player there is nothing to switch to.
- The menu texts are in English and Russian; other languages show the English.
- Turn `debug` back to `false` to hide the Debug and Cheats menus again.
