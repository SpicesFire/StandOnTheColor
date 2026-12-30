# Stand On The Color

[![DISCORD](https://img.shields.io/badge/DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/YF63R9dpPZ) [![WEBSITE](https://img.shields.io/badge/WEBSITE-F08A1D?style=for-the-badge&logo=googlechrome&logoColor=white)](https://spicesfire.com/standonthecolor/) [![MORE MODS](https://img.shields.io/badge/MORE%20MODS-F16436?style=for-the-badge&logo=curseforge&logoColor=white)](https://spicesfire.com/#mods) [![REPORT A BUG](https://img.shields.io/badge/REPORT%20A%20BUG-D83B3B?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/YF63R9dpPZ)

**The color roulette that lies to you.** A random color is called and you have 10 seconds to stand on it. Then everything else is gone, all the way down to the void. Orange? Run to that pumpkin. Light blue? There must be diamonds somewhere below you. Magenta? Pick a flower, make dye, color some wool and jump on it.

Ten seconds later the world comes back, and the next roulette starts spinning.

## New in 1.2
- **Clue rounds**: the screen says "Creeper", "Santa's beard" or "Black + White". Which color is that? Run!
- **Try it in Creative**: `/sotc creative true` lets you test rounds in Creative and watch them in Spectator, without points.
- **Forge 1.20.1**: since 1.2.3 players without the mod can join your server there too.

## Trick rounds: the roulette lies

| Round | What happens |
|---|---|
| **Trick** | The screen says **GREEN** in red letters. Follow the word or the ink? The rule changes every time, and nobody tells you whether you are right. |
| **Clue** | The screen says **Creeper**, not green. Work out which color is meant, then run. |
| **Reverse** | Do **not** stand on the called color. It goes, together with the ground under it. |
| **Own colors** | Every player gets a different color. Stand on somebody else's and you fall. |
| **Revenge** | Whoever fell chooses the next color. |

After the first two rounds about every third or fourth round is one of these. Own colors and revenge need at least two players. `/sotc tricks false` turns them all off.

**Running a server?** There is also a plugin for Paper, from 1.20.6 to 26.4.1.

## More ways to play
- **Letter mode**: `/sotc mode letter` calls a letter instead of a color. Stand on a block that starts with it. A block of diamond is safe on B and on D.
- **Flowers count**: a poppy keeps you safe on red, because the block under it stays too. You can even plant one at the last second.
- **Clickable menu**: `/sotc menu` shows every setting as buttons in the chat. Players need no mod for it.
- **Scores and streaks**: how many rounds in a row can you survive? `/sotc score` shows the best players of the world.
- **`/sotc check`**: look at a block and see which colors and letters it counts as.

## How a round goes

| Step | What happens |
|---|---|
| **1. The roulette spins** | A color is called for every player on the server. |
| **2. You run** | The text above your hotbar tells you whether you are safe. No block of that color nearby? Craft one. |
| **3. The world goes** | Every other block within 5 chunks disappears. Only the called color stays. |
| **4. The world returns** | After 10 seconds everything comes back, and the clock starts again. |

Open a world and click **[▶ START]** in the chat, or type `/sotc start`. The mod never starts by itself, so your worlds are safe.

## Commands

| Command | What it does |
|---|---|
| `/sotc start` · `/sotc stop` | Starts the game, or stops it and brings the world back at once |
| `/sotc menu` | All settings as buttons in the chat |
| `/sotc mode <color/letter>` | Play with colors or with letters |
| `/sotc now [color or letter]` | Starts a round right now |
| `/sotc tricks <true/false>` | Trick rounds on or off |
| `/sotc now <trick/clue/reverse/own>` | Starts such a round right now |
| `/sotc pick <color or letter>` | Revenge: the player who fell chooses (for everybody) |
| `/sotc check` | Which colors and letters the block you look at counts as (for everybody) |
| `/sotc score` | The best streaks of this world (for everybody); `/sotc score reset` clears them |
| `/sotc interval <seconds>` | Time between rounds (default 60) |
| `/sotc search <seconds>` | Time to find the color (default 10) |
| `/sotc gone <seconds>` | How long the world stays gone (default 10) |
| `/sotc radius <chunks>` | Radius around every player (default 5, up to 8) |
| `/sotc fair <true/false>` | Only call colors that can be found nearby or are carried |
| `/sotc islands <0-100>` | How many of 100 normal rounds call a color nobody has nearby, with wool islands to run to (default 25, 0 = off) |
| `/sotc faster <rounds>` | One second less every N rounds, down to 4 seconds (default 5, 0 = off) |
| `/sotc creative <true/false>` | Rounds also run in Creative, and in Spectator when nobody else plays. For testing: no points (default false) |
| `/sotc restore <true/false>` | `false` is permanent mode: what is gone is gone. It is not a button in the menu, so nobody turns it on by accident |

The other commands need operator rights. In single player the owner of the world can always use them, also with cheats off. More settings, such as disabled colors and your own block colors, are in `config/standonthecolor.json`. On Paper the file is `plugins/StandOnTheColor/standonthecolor.json`, and the permission `standonthecolor.admin` allows the settings without operator rights.

## Highlights
- **All 16 colors**, sorted the way a player sees them: diamond ore is light blue, sand is yellow, pumpkins are orange. Blocks from other mods are sorted automatically.
- **Two games in one**: colors or letters. In letter mode the English block names count, the same for everybody on the server.
- **Fair rolls**: only colors and letters you can find nearby or carry with you are called; the rest gets wool islands. Turn it off if you want it harder.
- **Your world comes back**: chests keep their items, animals return to their places, item frames and paintings stay on the wall.
- **Crash safe**: if the game closes in the middle of a round, the world is repaired the next time you open it.
- **Harder on request**: `/sotc faster 3` takes one second away every 3 rounds instead of every 5.
- **Permanent mode**: `/sotc restore false`. Make a backup first.
- **Multiplayer**: one color or letter for everybody, and a streak for each player. Only the server needs the mod; players can join without it.
- **Offline**: the mod never connects to the internet and downloads nothing.

## Requirements
- **Fabric**: Minecraft 26.4.1, 26.4, 26.3, 26.2, 26.1.2, 26.1.1, 26.1, 1.21.11, 1.21.10, 1.21.9, 1.21.8, 1.21.7, 1.21.6, 1.21.1 or 1.20.1, with Fabric Loader and **Fabric API**
- **NeoForge**: Minecraft 26.4.1, 26.4, 26.3, 26.2, 1.21.11, 1.21.8 or 1.21.1
- **Forge**: Minecraft 26.4.1, 26.4, 26.3, 26.2 or 1.20.1
- **Paper**: Minecraft 26.4.1, 26.3, 26.2, 26.1.2, 1.21.11, 1.21.10, 1.21.8, 1.21.1 or 1.20.6. Put the file into the `plugins` folder. The Paper files are on [the website](https://spicesfire.com/standonthecolor/) and on [GitHub](https://github.com/SpicesFire/StandOnTheColor/releases)
- In multiplayer only the server needs the mod.

## Languages
English, Türkçe, Deutsch, Español, Français, Português (BR), Русский, 简体中文

Players without the mod see English.

## Download

Get the file for your Minecraft version from [Releases](https://github.com/SpicesFire/StandOnTheColor/releases/latest) or from the [website](https://spicesfire.com/standonthecolor/).
