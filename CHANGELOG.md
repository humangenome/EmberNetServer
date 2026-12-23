# Changelog

All notable changes to EmberNet are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and EmberNet uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each version is split into **Server** (EmberNetServer and the mod it runs) and
**Client** (the EmberNet app and the mod it installs). A release publishes the
section for its own version verbatim as the release body, so a version with no
section here cannot be released.

## [Unreleased]

## [0.2.8] - 2026-12-29

### Server

#### Changed

- A player who tries to join a full server is told "This server is full." Before, the game said the server didn't answer. The player needs EmberNet 0.2.8 too. Players on 0.2.6 can still join your server, but they don't get that message.

### Client

#### Changed

- If Check for updates in Settings fails, it now says so and shows a Download EmberNet button. Before, it could tell you EmberNet was up to date when the check had failed.
- From this version on, an update keeps your current version until the new one has started, so EmberNet still opens if Windows blocks the new version.
- The app includes Microsoft's December 2026 .NET security update.

#### Fixed

- When a server is full, the game now says "This server is full." The server needs 0.2.8 too. Before, the game tried for about 30 seconds and then said the server didn't answer.

## [0.2.7] - 2026-12-05

### Server

#### Changed

- The server makes no backups while `Saves` or `Saves/backups` is a link, and its log says so. Use normal folders to get the hourly backups back.
- A linked folder inside `Saves/backups` is left alone and doesn't count toward the 6.
- Backups made by 0.2.6 and older stay where they are and don't count toward the 6. Delete the ones you don't need.

#### Fixed

- The server deletes only the backups it made itself, and still keeps the newest 6. Before, it could delete folders you put in `Saves/backups`, and folders in another place that `Saves/backups` was linked to.

## [0.2.6] - 2026-11-19

### Server

#### Changed

- A server whose `server.json` has an unknown setting, a value of the wrong kind or a broken line no longer starts on the default settings. It stops, and its log says what to fix, for example `"Pasword" is not a setting. Did you mean "Password"?` Before, a file like that opened the server with no password.

#### Fixed

- A connection that never finishes joining no longer takes up a player slot. Before, anyone could fill a server this way so real players couldn't join.
- A password longer than 64 characters is refused when the server starts. Players could never join a server that had one.

### Client

#### Fixed

- After a failed join with a new character, the game's main menu works again. Before, Play, Options and Exit did nothing until the game was closed.
- EmberNet no longer stops updating itself when the connection stalls during an update.
- EmberNet no longer installs an older version of itself if an old update file is sent to it again. Before, it took any genuine update file with a different version, older ones included.
- The EmberNet window fits on a screen scaled to 150%.

## [0.2.5] - 2026-11-13

### Server

#### Fixed

- After the Emberville demo update of Nov 13 (game version 0.20.26), players on EmberNet 0.2.4 couldn't join any server. On 0.2.5 they can join again. If you run your own EmberNet server, update it to 0.2.5 too.

### Client

#### Fixed

- After the Emberville demo update of Nov 13 (game version 0.20.26), EmberNet 0.2.4 showed no MULTIPLAYER button in the game, and Join in the app stopped at the game's main menu. Both work again in 0.2.5. The app updates itself when it starts.

## [0.2.4] - 2026-11-13

### Server

#### Added

- The server download now includes EmberNet's licence and the notices for the third-party code it carries (BepInEx and the libraries it loads). The source code of UnityDoorstop 4.5.0, which the server download ships unchanged, is attached to this release.

#### Removed

- Test-only start switches no longer work in a normal game. They were for our automated tests, for example a player who takes no damage, and any player could turn them on by adding them to the game's start line.
- If you run your own EmberNet server, update it to 0.2.4: on older versions any player on it could turn on these test cheats.

### Client

#### Added

- The app and the installer now include EmberNet's licence and the notices for the third-party code they carry. The source code of UnityDoorstop 4.5.0, which the installer places in your game folder unchanged, is attached to this release.

#### Changed

- The app carries the November 2026 .NET 10 security update.

#### Fixed

- EmberNet starts on Windows builds that only partly support a newer processor safety feature. On those PCs 0.2.3 could stop with "Your Windows doesn't fully support CET". If that happened to you, download `EmberNetSetup-latest.exe` from the EmberNet release page and run it once; your saved servers and settings are kept.
- EmberNet uses about half the processor time while it is minimized or in the tray, and Exit from the tray no longer hangs.

## [0.2.3] - 2026-10-30

### Client

#### Changed

- The EmberNet app runs on .NET 10, replacing .NET 8, which Microsoft stops supporting on November 10, 2026.

#### Fixed

- Updating the app no longer leaves it closed when your Windows user folder has an accented letter, `!` or `%` in its name. If that happened to you, download `EmberNetSetup-latest.exe` from the EmberNet release page and run it once; your saved servers and settings are kept.
- The app no longer restarts to update while you are joining a server. It waits until you are in, as it already did while Emberville was running.
- After an update, the app comes back minimized if it was minimized or in the tray, instead of opening a window over your game.

## [0.2.2] - 2026-10-28

### Client

#### Fixed

- Typing in chat no longer sets off game keys: letters no longer open the inventory, map, quests or other menus or use what your character is standing next to, Space no longer makes your character dodge, and Esc closes the chat line without opening the pause menu.

## [0.2.1] - 2026-10-22

The first EmberNet release: online co-op for the free Emberville demo, played on a dedicated server. Every player in the party installs EmberNet; stock Emberville cannot connect to an EmberNet server.

### Server

#### Added

- Runs the Emberville demo as a dedicated server on Windows, with no screen and no graphics card. Players join it by IP and port.
- The server runs the monsters, bosses, chests, doors, levers, quests and story for the whole party. A monster one player hits is hurt for everyone, the party moves between maps together, and story scenes wait for every player.
- A join password and a player limit, 4 by default and up to 16, set in `EmberNetServer\server.json` with the server's name, port and world.
- The world is saved every few minutes and on shutdown, with an hourly backup kept six deep.
- A status file the server writes and a commands file it reads (`save`, `say`, `kick`, `shutdown`), so a script or a control panel can see who is on and run it.
- The server answers a status question on its game port (name, players, version, password), which the EmberNet app shows in its server list.

### Client

#### Added

- The EmberNet app: add a server's `ip:port`, see whether it is up, who is on it and which version it runs, pick a character and click Join. The app installs the mod and starts Emberville with that character.
- A MULTIPLAYER menu in Emberville itself, to join a server by address.
- Bring your single-player character to a server, or make a new one there. The app lists, renames, deletes and restores the characters on your PC.
- Every player sees the others with their own look and name, and Enter opens the party's text chat.
- Remove from Emberville in the app's Settings takes the mod out again. Single-player is unchanged with it in.
