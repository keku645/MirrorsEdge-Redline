<p align="center"><img src="docs/redline.png" alt="Mirror's Edge Redline"></p>

# Mirror's Edge Redline

Online multiplayer for **Mirror's Edge** (PC, 2009), inside the game's own menus. Create a lobby or join one, up to 16
players, and play.

**[Download](#install)** · [What is new](../../releases/latest) · [Discord](https://discord.gg/CKKXqGeU62)

<p align="center"><img src="docs/race.jpg" alt="A race: another runner ahead as a red silhouette, the runners' progress on the left and the time on the right"></p>

## Maps

For now there is one map: the **training area**, for every mode but the race. More maps will come.

Races are run on the campaign's own chapters.

## Game modes

### Pursuit
Runners against cops, one round for each bag. The runners pick up the bag, pass it to each other and take it to the stash
point, where a helicopter waits for them, but not for long. The cops have one weapon each, and have to stop whoever carries
the bag and search it. If you fall, your team mates have ten seconds to lift you; if nobody does, you watch your team until
the next bag, or the other team once nobody is left in yours. Only a bag delivered or searched is a point: if a whole team
falls, the other one still has to do it. The first team to the goal wins. If the time runs out, the team ahead wins; if they
are tied, the next bag decides.

### Conquest
Runners against cops. Stand in a point to capture it, the faster the more of you there are. Each team starts with its
tickets: they drain while the other team holds most of the points, and every respawn costs one. A team out of tickets loses.

### Team Deathmatch
Runners against cops. Every elimination is a point for your team. The first team to the goal wins, or the one with more
points when the time runs out. You choose your character and your weapons each time you deploy.

### Free For All
The same without teams: every player against every other, and the first one to the goal wins.

### Tag
One player is it and has to tag another, with a touch or a hit, to pass it on. Everyone who is not it scores every second,
and faster the closer they stay to the one who is. If you fall, you lose points and you are it. The last seconds score
double, and the most points win the round.

### Hide and Seek
The hiders have a few seconds to hide while the seekers wait with a black screen. Once hidden, you have to stay in your spot:
leave it and the seekers see where you are. Whoever is found, or falls, seeks too. The hiders win if one of them is still
hidden when the time runs out.

### Race
The whole campaign or a single chapter, against other runners. Everybody runs in their own world and sees the others as
silhouettes, with the usual speedrun timing and everyone's progress on the left of the screen. The race goes on for a while
after the first one finishes, and the others can be watched live.

### Free Roam
No goal and no rounds. Save your own point, go back to it whenever you want, and practise or play around with your friends.
The host chooses whether hits do nothing, push or hurt.

The owner of the lobby can change the rules of each mode: goals, times, damage, respawns and more.

## What else is in it

- 20 characters, 9 runners and 11 cops, among them Faith, Celeste, Jacknife, Ropeburn, Kate and Miller. Some are unlocked
  by playing, and Faith can change her clothes.
- Takedowns, disarms, and team mates you can revive.
- Levels, ribbons, badges and a profile with your statistics.
- Chat in the lobbies, in the matches and in the races.
- A waiting room with map rotation, passwords and admins, and a spectator mode with first person, third person and
  free cameras.
- No ports to open. If the host leaves, the match goes on with another one.
- 10 languages: English, Spanish, French, German, Italian, Portuguese, Polish, Czech, Hungarian and Russian.
- The campaign, the time trials and the speedruns stay as the original game.

| | |
| --- | --- |
| ![Lobby browser](docs/lobbies.jpg) | ![Choosing a character](docs/characters.jpg) |
| ![Badges](docs/badges.jpg) | ![Player profile](docs/profile.jpg) |

## What you need

- Mirror's Edge for PC from Steam, the EA App or GOG. The old DVD version does not work.
- About 1.3 GB of free disk space.
- A MedgeNet account. The game asks for it the first time and you can create it there. It is not an EA account.

## Install

1. Close the game.
2. [Download the mod](../../releases/download/v1.0.1/MirrorsEdge_Redline_1.0.1.7z) (364 MB) and open the file with
   [7-Zip](https://www.7-zip.org/).
3. Copy the folders `Binaries` and `TdGame` into the game's folder, the one that already has a `Binaries` and a `TdGame`
   (on Steam: right click the game > Manage > Browse local files). If Windows asks, say yes.
4. Start the game as always. The first time you open the lobbies it brings itself up to date: restart it when it says so.

## Play

In the main menu, under **MULTIPLAYER**, choose **SEARCH LOBBY**. Join a lobby or create your own. When everybody is
ready, the match starts. Looking for people? In the lobby you create, **POST TO DISCORD** tells it to the ones who are looking for
a match, with a **JOIN** button that takes them straight in.

The menus work with a controller too: the directional pad goes from button to button, A presses them and B goes back. To write a
name, a password or in the chat you need the keyboard.

Everybody in a lobby needs the same version of the mod.

## Updates

From 1.0.1 on, the mod updates itself. When you open the lobbies it asks this page for a newer version, downloads only the
files that changed and tells you when to restart the game. Nothing about you is sent. To turn it off, make an empty file
named `MEMultiplayer.noupdate` in the game's `Binaries` folder.

## Discord

While you are in a lobby, your own Discord shows it in your profile: the mode and the map, your level, how many players there are
and a **Join** button. You can also invite people from any chat. In a lobby with a password, or a hidden one, only who you invite or
let in can join.

Join takes you to the lobby, also with the game closed: for that, the mod writes down in Windows how to open the game. With the game
at its main menu and Discord open, the game tells the lobby server the number of your Discord account, only for it to know that it was
you who pressed JOIN. It is not kept.

To turn all this off, use Discord's own setting for your activity, or put `"Discord": {"Activity": false}` in
`%APPDATA%\MMultiplayer\mmultiplayer-settings.json`.

## Changed files

To play online, the mod's characters, weapons and modes have to be its own. The game looks at them in the main menu, and if one
was changed, a window says which one: **REPAIR** downloads the right one, and it is in its place the next time you start the
game. The lobby server is only told which of those files are not the mod's. Maps are not checked, and you can mod the campaign as
always.

## Good to know

- **MedgeNet launcher:** do not open it at the same time. This mod already includes what it needs from it.
- **Mirror's Edge Tweaks:** they work together. Use version 5.0.0 or newer, and leave its "Skip Online Check" setting off:
  with it on, the game never connects.
- **Console commands and cheats** do not work in multiplayer. If you used commands that change the game before opening the
  lobbies, restart the game to play online.

## If something goes wrong

- **No SEARCH LOBBY in the menu:** check that `MEMultiplayer.dll` and `xinput1_3.dll` are in the game's `Binaries` folder,
  and that your antivirus has not removed them.
- **"Server offline":** the multiplayer server is stopped, for maintenance most of the times. The game goes on trying by
  itself.
- **"The multiplayer could not start":** another mod is in the way, or your game is not the Steam, EA App or GOG one. Take the
  other mods out one by one.
- **Anything else:** ask on [Discord](https://discord.gg/CKKXqGeU62) or open an [issue](../../issues), and attach
  `%APPDATA%\MMultiplayer\me-multiplayer.log` (paste that path in the Windows Explorer address bar). If you have started the
  game again since then, attach `me-multiplayer.1.log` too: the last three sessions are kept. Do not post the files of the
  `dumps` folder in public: they hold part of the game's memory.

## Uninstall

1. Delete from the game's folder:
   - `Binaries\xinput1_3.dll`, `MEMultiplayer.dll`, `MedgeNetClient.dll` and `MedgeNetClient.ini`
   - `TdGame\CookedPC\MEMultiplayer.u`
   - `TdGame\CookedPC\Multiplayer` (the whole folder)
   - `RedlineUpdate` (the whole folder, if it is there)
   - `TdGame\Localization\<language>\TdMultiplayer.<language>`
2. On Steam, verify the game's files (right click the game > Properties > Installed Files > Verify).
3. If you want, delete `%APPDATA%\MMultiplayer` (your settings).
4. If you want, delete how Discord opens the game. In the Windows command prompt:
   `reg delete "HKCU\Software\Classes\discord-1586641520042446880" /f`

## Credits

- [MedgeNet](https://github.com/softsoundd/MedgeNet) (accounts and online services) and SofTimer (the race's timing):
  softsoundd.
- [mmultiplayer](https://github.com/softsoundd/mmultiplayer), the mod this one grew from: btbd, Toyro98, softsoundd and
  its contributors.
- MEModKit and research on the game's network code: corny.
- Some 3rd person parkour animations: HITS (Hole in the Sleeve Game Studios), used with their permission.
- Third party audio: [THIRD_PARTY_AUDIO.txt](THIRD_PARTY_AUDIO.txt). Software licenses:
  [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

A free fan project, not affiliated with or endorsed by Electronic Arts or DICE. Mirror's Edge, Mirror's Edge Catalyst and
their content belong to Electronic Arts. You need your own copy of the game.
