# OpenTH and CorsixTH compared

OpenTH is built on [CorsixTH](https://github.com/CorsixTH/CorsixTH), the open-source remake of Bullfrog's Theme Hospital (1997). It keeps everything CorsixTH has and adds online multiplayer for up to 8 players, computer players (bots) and a number of other changes. This page lists the differences.

Compared here: **CorsixTH 0.70.3** (22 November 2026) and **OpenTH 1.6.0** (stable build 305e85d6, 11 December 2026). OpenTH also contains the newer work on CorsixTH's development branch up to 22 November 2026 (for example reputation as in the original game, the redone Settings windows and Turkish), which CorsixTH will ship in its next release.

Both need your own copy of Theme Hospital (GOG, Steam, EA app or the original CD).

## At a glance

| | CorsixTH 0.70.3 | OpenTH |
|---|---|---|
| Single player campaign and custom levels | Yes | Yes, the same |
| [Online multiplayer](Playing-online) | No | Yes, 2 to 8 players over the internet or a LAN |
| Ways to play together | N/A | One shared hospital, a hospital each as a team (co-op), or a race |
| [Computer players in multiplayer](Bots-and-assistants) | N/A | Bots at three levels (easy, normal, hard) for empty places |
| [Dirty tricks against rivals](Dirty-tricks) | N/A | 9 tricks, 3 levels each |
| [Land auctions](Land-auctions) | N/A | Yes, with a gavel and a countdown |
| Servers | N/A | EU1 (Helsinki), US1 (New Jersey), EU2 (test builds), or your own (more added on request) |
| [Main menu](Professor-main-menu) | A list of buttons | Theme Hospital's own menu: the professor walks in and points at his skull chart (or a list of buttons on Argus's town picture: Settings > Customise > Main Menu) |
| Window colour | Purple | Green, the main menu's colour |
| Menu font | Theme Hospital's | Arcade by default; Press Start 2P, Bungee, Bungee Bold, Silkscreen or Theme Hospital's in Settings > Customise |
| [Music](Music-and-jukebox) | Theme Hospital's songs, or your own folder | The same, plus 23 new songs in the style of the original |
| [Jukebox](Music-and-jukebox) | One column | As many columns as the list needs |
| [Internet radio](Internet-radio) | No | Any station, from the jukebox, instead of the music (Windows and macOS) |
| [Room counts in the build window](Room-counts) | No | How many rooms of each kind you have, and a red count of the kinds you lack |
| Level-won letter | Movie only (the letter is on CorsixTH's development branch) | The movie ends on the letter, typed out |
| Game speed of a new game | Normal | Slower |
| Updates | Download each release | Multiplayer: the game downloads the server's version by itself |
| macOS app | DMG | Apple Silicon, macOS 26 or newer, signed and notarized by Apple |

## Multiplayer

None of this exists in CorsixTH, which is a single player game.

| Feature | In OpenTH |
|---|---|
| Players | Up to 8, people and bots. Windows, Linux and Mac players play together, each in their own game language and with any edition of Theme Hospital |
| One shared hospital | Everybody builds, hires and runs the same hospital, on the campaign levels 1 to 12 |
| Co-op | A hospital each; the team wins when every hospital reaches its goals |
| Races | Everyone for themselves, team against team, or team mates sharing one hospital against another team. Up to 4 teams |
| Levels for several hospitals | 10, among them MOUNT EVEREST (6 hospitals), TEAM TOWN and CROSSROADS (8 hospitals, maps by Matroftt) |
| Goals | Checked every month; the winner can play on |
| [Lobby](Playing-online) | Rooms named after their host, with passwords; a level browser with map previews; chat before the game; a map of who plays where; starting with places empty |
| Game options for the room | Land auctions (contested plots, every plot, or off), dirty tricks, research sharing, allied bots building, rat attacks |
| Colours and teams | 8 colours: patients wear their hospital's colour, with a bar of it at their feet. Same colour = one hospital, same team = win together |
| [Bots](Bots-and-assistants) | Run by the server. Easy, normal (the default, no cheats) or hard (cheats a little). They research, build, hire, train, borrow, bid at auctions, play dirty tricks and chat. Normal and hard bots learn hospital layouts from expert players' games |
| A bot on your team | Takes requests in the chat ("Agnes, build a psychiatry") and runs your hospital while you are away |
| [Assistant](Bots-and-assistants#assistants) | A bot that helps in your own hospital without taking a place, even in a room of eight; you choose its jobs (MULTIPLAYER > ASSISTANT), and it runs your hospital when you leave |
| [Dirty tricks](Dirty-tricks) (races) | Evil handyman, epidemic, emergency, rat attack, headhunter (you pick whom to tempt away), broken boiler, smear campaign, espionage, and the original game's litter bomb. Stronger levels unlock month by month; the adviser tells you how each trick went |
| [Land auctions](Land-auctions) | A plot next to another hospital's land goes to auction; the game stands still, and you can borrow while bidding |
| [Trading](Trading-and-chat) | Send or ask for money, offer staff (free or for a price), give reputation, refer patients, share research, hand plots to an ally |
| Looking at others | N for the next hospital, Shift+N to go home; the Players window shows each hospital's team, ping, value, balance and reputation |
| [Chat](Trading-and-chat#chat) | To everybody, your team or one player |
| Speed and pause | Pause is instant for everybody; a new speed is put to a vote. Faxes and questions do not stop the game for others |
| Saving | Save a multiplayer game (Shift+S saves everybody's) and continue it later from the lobby |
| Out-of-sync games | The server runs its own copy of every game and quietly repairs a game that differs |
| Dropping out | Rejoin under the same name; a bot stands in for you meanwhile. Others can join a running game in a bot's place or that of a player who left |
| Updates | "Get the server's version of the game": a download signed by OpenTH; the game restarts and joins again by itself |
| [Tips](Multiplayer-tips) | A tips box beside the multiplayer windows: keys, selling corridor objects, each dirty trick and the answer to it (English and Russian) |
| [Play as another hospital](Play-as-hospital) | For developers: a saved multiplayer game opened on its own, with debug on, can be seen from any hospital's side (DEBUG > PLAY AS HOSPITAL), a bot's too |
| Not yet | Encryption: passwords and traffic are not encrypted |

## Single player and the whole game

These changes reach single player too.

| Feature | CorsixTH 0.70.3 | OpenTH |
|---|---|---|
| Main menu | A list of buttons | The professor's menu from the original game: he walks in (and walks off when you start a game or quit), points his stick at the skull chart, and the skeleton holds the extra items (custom campaign, single scenario, map editor, Discord). Settings > Customise > Main Menu switches to a list of buttons on Argus's picture of a town with two hospitals. Wide screens get a fill beside his movies |
| Windows and menus | Purple windows, the game's font | Green windows; the menus and the lobby in an arcade font (five others to pick in Settings > Customise > Menu Font) |
| Tips window | Opens with the main menu | On the professor's menu: from the chalk "Want some tips?" on the blackboard |
| Music | Theme Hospital's songs | Also 23 new OpenTH songs, played after the game's own. Untick any in the jukebox; with your own music folder only that plays |
| Jukebox | One long column | Columns side by side, so a long list fits on the screen |
| [Internet radio](Internet-radio) | No | Type or paste a station's address (http, https, .pls or .m3u) in the jukebox's last row; it plays instead of the music and the game remembers it. Windows and macOS |
| [Build window](Room-counts) | Room kinds per department | Each kind shows how many you have (a red 0 for kinds you lack), and the build button counts the kinds you lack; a green tick on the research button once everything is researched |
| Level won | The movie | The movie ends on the letter, typed out with a typewriter sound; tick or cross to answer |
| Epidemic cover-up | Nurses cannot vaccinate patients who are walking ([CorsixTH issue #3017](https://github.com/CorsixTH/CorsixTH/issues/3017)) | Argus's fix: a marked patient gets the nearest free nurse from anywhere in the hospital, walking or not, and marked patients come first |
| New game speed | Normal | Slower (saved games keep their speed) |
| Text | Unicode font | A smoother Unicode font sized to each window; names in other alphabets work everywhere |
| Town map | Labels can overlap their values | Labels kept clear of their values |
| Program | CorsixTH | OpenTH, with its own icon. Settings and saves stay in CorsixTH's folders, so both share them |
| AI rival hospitals, rats in single player | Not yet | Not yet (rats come as a dirty trick in multiplayer races) |

## Downloads

| | CorsixTH 0.70.3 | OpenTH |
|---|---|---|
| Windows | Installer or zip | 64-bit zip; `OpenTH.exe` is signed |
| Linux | AppImage | tar.gz for Ubuntu 24.04, Linux Mint 22 or newer (x86_64) |
| macOS | DMG | Zip for Apple Silicon (M1 or later), macOS 26 or newer, signed and notarized by Apple |
| Intel Macs, 32-bit systems | | Not yet |
| Where | [CorsixTH releases](https://github.com/CorsixTH/CorsixTH/releases) | [openth.org/download](https://openth.org/download) or [OpenTH releases](https://github.com/openth-org/openth/releases) |

## Shared work

OpenTH follows CorsixTH's development branch and sends fixes back: the level-won letter, a macOS movie crash fix and a piece of technical groundwork are already merged into CorsixTH and will be in its next release. In turn, CorsixTH's development branch has a few changes from after 22 November 2026 that OpenTH does not have yet, such as clicking to skip the level-won movie. We inspire each other and are equally committed to bug fixing.

*Last checked: 1 December 2026.*
