<div align="center">

<img src="docs/cs2fow-logo.png" width="720" alt="CS2FOW">

### Server-side anti-wallhack for Counter-Strike 2 community servers

*A wallhack can't show a player your server never sent.*

[![Status](https://img.shields.io/badge/status-legacy-d29922?style=flat-square)](https://karola3vax.com)
[![Version](https://img.shields.io/badge/version-0.3.6-5c7cfa?style=flat-square)](https://github.com/karola3vax/CS2FOW/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-5c7cfa?style=flat-square)](#-installation)
[![Metamod](https://img.shields.io/badge/Metamod%3ASource-2.x-5c7cfa?style=flat-square)](https://www.sourcemm.net/)
[![License](https://img.shields.io/badge/license-AGPL--3.0-2ea44f?style=flat-square)](LICENSE)

[**Current version**](https://karola3vax.com) · [**Discord**](https://discord.com/invite/gaAUsKAuqQ) · [**Releases**](https://github.com/karola3vax/CS2FOW/releases) · [**Support the project**](https://buymeacoffee.com/karola3vax)

</div>

---

> [!IMPORTANT]
> **This is the legacy open-source version, and it is no longer maintained.**
> It isn't updated for current CS2 builds. After a game update it may switch itself off rather than risk hiding the wrong player.
> The actively developed CS2FOW and CS2AC are available at **[karola3vax.com](https://karola3vax.com)**, with a free 7-day trial.

<details>
<summary><b>Why development moved to closed source</b></summary>
<br>

CS2AC and CS2FOW started here as open-source projects, and I loved building them in the open. Several things made that impossible to keep up:

- I kept losing access to this GitHub account for weeks at a time.
- People copied the code and sold it as their own without respecting the license.
- Cheat developers read the source to learn exactly how the protection works.
- Keeping it working through every CS2 update became a full-time job.

So development moved to closed source, where the work can be protected and keep going. It never stopped.
Thank you to everyone who starred, tested, reported bugs and believed in this project early on. It's a big part of why it still exists.

</details>

## 📑 Contents

- [Overview](#-overview)
- [What it protects](#-what-it-protects)
- [Showcase](#-showcase)
- [How it works](#-how-it-works)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Console commands](#-console-commands)
- [Troubleshooting](#-troubleshooting)
- [Credits](#-credits)
- [License](#-license)

## 🔎 Overview

A wallhack works because the server tells every player where all enemies are, even the ones behind walls. **CS2FOW stops that.** When a wall or a smoke fully hides an enemy from you, your server simply doesn't send you their position, so the cheat has nothing to draw. The moment the enemy could actually be seen, they're sent again as normal.

| | |
| --- | --- |
| **Server-side only** | Players install nothing, and it can't get anyone VAC-banned. |
| **Community servers** | Runs on servers you host yourself, not in Premier or Valve matchmaking. |
| **Any map** | Official, custom and Workshop maps are prepared automatically. |
| **Fail-open** | If CS2FOW is ever unsure, it shows the player rather than risk hiding someone who should be visible. |

## 🔒 What it protects

| Protected | Unchanged |
| --- | --- |
| ✅ Enemies fully hidden behind **walls** | 🔊 Footsteps and gunshots still play |
| ✅ Enemies hidden behind **smoke** | 🔫 Wallbangs through cover still work |
| ✅ **HE grenades** briefly open a gap through smoke, like in the game | 💣 Bomb, dropped weapons, grenades and fire stay visible |
| ✅ The hidden player's **weapons and gloves** | 👥 Teammates, spectators and dead players see everything |

> [!NOTE]
> Doors and breakable objects don't block sight yet. No tool stops every kind of cheating; CS2FOW removes what wallhacks need most, the live position of enemies you can't see.

## 🎬 Showcase

<table>
<tr>
<td width="50%" align="center"><img src="docs/ancient.gif" width="100%" alt="CS2FOW hiding players behind walls on Ancient"><br><sub><b>Ancient, A site</b></sub></td>
<td width="50%" align="center"><img src="docs/smokeandhegrenade.gif" width="100%" alt="CS2FOW hiding players behind smoke, and an HE grenade opening a gap"><br><sub><b>Smoke, opened by an HE grenade</b></sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/cache.gif" width="100%" alt="CS2FOW on Cache A site"><br><sub><b>Cache, A site</b></sub></td>
<td width="50%" align="center"><img src="docs/dust2b.gif" width="100%" alt="CS2FOW on Dust II B site"><br><sub><b>Dust II, B site</b></sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/dust2long.gif" width="100%" alt="CS2FOW on Dust II long"><br><sub><b>Dust II, Long</b></sub></td>
<td width="50%" align="center"><img src="docs/mirageaside.gif" width="100%" alt="CS2FOW on Mirage A site"><br><sub><b>Mirage, A site</b></sub></td>
</tr>
</table>

## 🧠 How it works

<img src="docs/scan_cbbl.png" align="right" width="360" alt="A baked 3D copy of Cobblestone's walls">

1. **Bake.** The first time a map loads, CS2FOW builds a compact 3D copy of its walls. Until it's ready, everyone stays visible.
2. **Check.** It continuously tests whether each enemy could be seen from each player's eyes, through walls and smoke.
3. **Withhold.** Enemies that are fully hidden aren't sent to that player. A short hold keeps players from flickering at edges.
4. **Restore.** As soon as an enemy could be seen, they're sent again.

<br clear="right">

## 📦 Installation

**Requirements:** a Windows or Linux CS2 dedicated server with [Metamod:Source](https://www.sourcemm.net/) 2.x, on a CPU with AVX support (almost every modern CPU has it).

1. Download the Windows or Linux package from [**Releases**](https://github.com/karola3vax/CS2FOW/releases).
2. Unzip it into your server's `game/csgo` folder. The archive starts with the `addons`, `cfg` and `tools` folders, so everything lands in the right place.
3. Start the server and load a map.
4. Run `cs2fow_status` in the server console to confirm it's running.

> [!WARNING]
> This legacy version receives no updates. After a CS2 update it may switch itself off on purpose.

## 📝 Configuration

All settings live in `cfg/cs2fow.cfg`, and every option is explained there. Run `cs2fow_reload` after a change. Keep the file's last line (`cs2fow_config_loaded`) where it is.

| Setting | Description |
| --- | --- |
| `cs2fow_enable` | Turns CS2FOW on (`1`) or off (`0`). |
| `cs2fow_smoke_occlusion` | Lets smoke hide enemies too. |
| `cs2fow_he_clear_seconds` | How long an HE grenade's gap through smoke lasts. `0` turns it off. |
| `cs2fow_filter_teammates` | Also hide teammates behind walls (off by default). Free-for-all modes are handled automatically. |
| `cs2fow_visibility_hold_ms` | Keeps a player visible for about a second after being seen, so they don't flicker. |

## 💻 Console commands

| Command | Description |
| --- | --- |
| `cs2fow_status` | Short health and protection summary. |
| `cs2fow_reload` | Reloads and validates the settings file. |
| `cs2fow_check_config` | Points out settings that need attention. |
| `cs2fow_metrics` | Detailed performance numbers. |
| `cs2fow_check_update` | Checks for an update now. |
| `cs2fow_help` | Lists all administrator commands. |

## 🔧 Troubleshooting

<details>
<summary><b>Status says AVX is missing</b></summary>
<br>
Your server's CPU, or its virtual machine, doesn't offer AVX. Ask your host to enable it.
</details>

<details>
<summary><b>The map bake fails on Linux with "permission denied"</b></summary>
<br>

```bash
chmod +x game/csgo/tools/cs2fow_baker
chmod +x game/csgo/tools/vrf/linux64/Source2Viewer-CLI
```
</details>

<details>
<summary><b>Status says the server program doesn't match</b></summary>
<br>
CS2 has updated and this legacy version doesn't know the new game files. It stays off on purpose, so nobody is hidden incorrectly.
</details>

## 🤝 Credits

**CS2FOW is created and maintained by [karola3vax](https://github.com/karola3vax).**

- **Contributors:** OkaySleepy (clearer Linux bake permission errors), Berkay Muvaffak (instant update check command).
- **Built on:** [Metamod:Source](https://github.com/alliedmodders/metamod-source), the [Source 2 SDK](https://github.com/alliedmodders/hl2sdk), [MaskedOcclusionCulling](https://github.com/GameTechDev/MaskedOcclusionCulling), [cgltf](https://github.com/jkuhlmann/cgltf), [miniz](https://github.com/richgel999/miniz), [PicoSHA2](https://github.com/okdshin/PicoSHA2) and [ValveResourceFormat](https://github.com/ValveResourceFormat/ValveResourceFormat). The CheckTransmit integration pattern is adapted from [CS2KZ](https://github.com/KZGlobalTeam/cs2kz-metamod) and [CS2Fixes](https://github.com/Source2ZE/CS2Fixes).

See [NOTICE](NOTICE), [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES) and [DATA_NOTICE](DATA_NOTICE) for details.

<div align="center">
<br>
<a href="https://github.com/karola3vax/CS2AC"><img src="docs/cs2ac-logo.png" width="420" alt="CS2AC"></a>
<br>
<b>Works well with CS2AC.</b> CS2FOW hides what you can't see; CS2AC catches cheating behavior.<br>Both run only on your server, side by side.
<br><br>
</div>

## 📄 License

CS2FOW is free software under the [GNU AGPL-3.0](LICENSE), with an attribution term under section 7(b): any copy, fork or derived work must keep the copyright notices, the [NOTICE](NOTICE) file and the credit **"CS2FOW by karola3vax"**. Versions up to commit `d1ccc98` (2026-10-06) were released under the MIT license. Generated map data comes from Counter-Strike 2 game data; see [DATA_NOTICE](DATA_NOTICE). Third-party components keep their own licenses.

---

<div align="center">
<sub>
CS2FOW © 2026 <a href="https://github.com/karola3vax">karola3vax</a> ·
<a href="https://karola3vax.com">karola3vax.com</a> ·
<a href="https://buymeacoffee.com/karola3vax">Buy me a coffee</a>
</sub>
</div>
