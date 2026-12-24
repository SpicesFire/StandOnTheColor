# Stand On The Color

[![DISCORD](https://img.shields.io/badge/DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/YF63R9dpPZ) [![WEBSITE](https://img.shields.io/badge/WEBSITE-F08A1D?style=for-the-badge&logo=googlechrome&logoColor=white)](https://spicesfire.com/standonthecolor/) [![MORE MODS](https://img.shields.io/badge/MORE%20MODS-F16436?style=for-the-badge&logo=curseforge&logoColor=white)](https://spicesfire.com/#mods) [![REPORT A BUG](https://img.shields.io/badge/REPORT%20A%20BUG-D83B3B?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/YF63R9dpPZ)

**A random color is called. You have 10 seconds to stand on it.** Then everything else is gone, all the way down to the void. Orange? Run to that pumpkin. Light blue? There must be diamonds somewhere below you. Magenta? Pick a flower, make dye, color some wool and jump on it.

Ten seconds later the world comes back, and the next roulette starts spinning.

## New in 1.0.1
- **Crash fixed**: rounds no longer crash the game when ScalableLux (or another mod that replaces the light engine) is installed.
- **Correct light** after the world comes back, also with these mods.

## New in 1.0.0
- **The color roulette**: one color for everybody, once a minute.
- **The hole**: every other block within 5 chunks disappears, from the sky down to bedrock.
- **The way back**: chests, animals and paintings return. Blocks you placed in the hole stay.
- **Fair colors**, **faster rounds** and a **permanent mode** for the brave.
- **Crash safe**: the area is saved to disk before a single block disappears.
- **12 builds**: Fabric, NeoForge and Forge, from 1.20.1 to 26.4.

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
| `/sotc now [color]` | Calls a color right now |
| `/sotc interval <seconds>` | Time between rounds (default 60) |
| `/sotc search <seconds>` | Time to find the color (default 10) |
| `/sotc gone <seconds>` | How long the world stays gone (default 10) |
| `/sotc radius <chunks>` | Radius around every player (default 5, up to 8) |
| `/sotc fair <true/false>` | Only call colors that can be found nearby or are carried |
| `/sotc faster <rounds>` | One second less every N rounds (0 = off) |
| `/sotc restore <true/false>` | `false` is permanent mode: what is gone is gone |

Commands need operator rights. In single player the owner of the world can always use them, also with cheats off. More settings, such as disabled colors and your own block colors, are in `config/standonthecolor.json`.

## Highlights
- **All 16 colors**, sorted the way a player sees them: diamond ore is light blue, sand is yellow, pumpkins are orange. Blocks from other mods are sorted automatically.
- **Fair rolls**: only colors you can find nearby or carry with you are called. Turn it off if you want it harder.
- **Your world comes back**: chests keep their items, animals return to their places, item frames and paintings stay on the wall.
- **Crash safe**: if the game closes in the middle of a round, the world is repaired the next time you open it.
- **Faster and faster**: `/sotc faster 3` takes one second away every 3 rounds, until nobody is left standing.
- **Permanent mode**: `/sotc restore false`. Make a backup first.
- **Multiplayer**: one color for everybody. Only the server needs the mod; players can join without it.
- **Offline**: the mod never connects to the internet and downloads nothing.

## Requirements
- **Fabric**: Minecraft 26.4, 26.3, 26.1.2, 1.21.10, 1.21.1 or 1.20.1, with Fabric Loader and **Fabric API**
- **NeoForge**: Minecraft 26.4, 26.3 or 1.21.1
- **Forge**: Minecraft 26.4, 26.3 or 1.20.1
- In multiplayer only the server needs the mod.

## Languages
English, Türkçe, Deutsch, Español, Français, Português (BR), Русский, 简体中文

Players without the mod see English.

## Download

Get the file for your Minecraft version from [Releases](https://github.com/SpicesFire/StandOnTheColor/releases/latest) or from the [website](https://spicesfire.com/standonthecolor/).
