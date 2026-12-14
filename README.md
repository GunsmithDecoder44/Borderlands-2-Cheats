# Borderlands 2 Cheats

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-16a34a?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0f766e?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-dc2626?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-d97706?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-b45309?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

*Your personal toolbox for tweaking the Borderlands 2 experience, written in Python and designed for ease of use.*

---

## Quick Pitch

Borderlands 2 is a massive, loot‑driven shooter that rewards experimentation. Whether you’re a newcomer looking to smooth the learning curve, a speedrunner hunting the perfect configuration, or a veteran who simply enjoys tinkering with game variables, this repository gives you a clean, well‑documented set of scripts that let you adjust a wide range of in‑game parameters without touching the original executable. All modifications are performed through safe, reversible configuration files, keeping your installation pristine while granting you the freedom to shape the gameplay to your taste.

---

## What You’ll Get

| Item | Description |
|------|-------------|
| **Core CLI utility** (`bl2cheat.py`) | A single‑file command‑line interface that loads, validates, and applies changes to the game’s `DefaultEngine.ini` and `DefaultGame.ini`. |
| **Modular command set** | Over 30 distinct commands covering weapon stats, enemy scaling, player attributes, loot tables, and visual tweaks. |
| **Built‑in safety checks** | Automatic backups of original configuration files, checksum verification, and a “dry‑run” mode that shows the exact changes before they are written. |
| **Comprehensive documentation** | Detailed help output (`--help`), an exhaustive command reference table in this README, and inline docstrings for each function. |
| **Cross‑platform compatibility** | Works on Windows 10/11 (default installation path auto‑detected) and on Linux/macOS when running the Windows version via Proton or Wine. |
| **Extensible architecture** | Adding new commands is as simple as creating a Python function and registering it in `commands.py`. No recompilation required. |
| **Version‑controlled backups** | Each run creates a timestamped backup folder (`backups/YYYYMMDD_HHMMSS`) so you can revert to any previous state with a single command. |
| **Community‑ready** | The repository follows the Contributor Covenant, includes a `CODE_OF_CONDITIONS.md`, and is ready for pull requests that extend the command set. |

---

## First Run – Getting Started

### 1. Prerequisites

| Requirement | Minimum version | Why it matters |
|-------------|----------------|----------------|
| **Python** | 3.9 or newer | The script uses type hints and the `pathlib` library introduced in 3.9. |
| **pip** | 22.0+ | Needed to install the tiny helper library `tomlkit` that parses the ini files safely. |
| **Borderlands 2** | 2.0.0 or later | The scripts target the official Steam/Origin releases. Modded versions may need additional configuration. |

> **Tip:** If you already have a Python environment (e.g., through Anaconda or a virtualenv), you can skip the system‑wide install and activate your environment before proceeding.

### 2. Clone the repository

```bash
git clone https://github.com/yourusername/Borderlands-2-Cheats.git
cd Borderlands-2-Cheats
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

The only external requirement is `tomlkit`, which provides a robust parser for the ini‑style files used by the game.

### 4. Verify the installation

Run the help command to ensure everything is wired correctly:

```bash
python bl2cheat.py --help
```

You should see a neatly formatted list of available commands, global options, and usage examples. If an error appears, double‑check that your Python version meets the minimum requirement and that the `requirements.txt` file installed cleanly.

### 5. Create a backup (optional but recommended)

Although the script automatically backs up the original files on first use, you may want to create a manual snapshot before making any changes:

```bash
python bl2cheat.py backup
```

You’ll find a new directory under `backups/` with a timestamped copy of the configuration files.

### 6. Apply a simple change

As a sanity check, let’s increase the player’s health regeneration rate:

```bash
python bl2cheat.py set player.regen_rate 2.5
```

The script will:

1. Load the current `DefaultEngine.ini`.
2. Show a diff of the line that will be altered (unless `--quiet` is supplied).
3. Write the new value to the file.
4. Record the operation in `bl2cheat.log`.

Launch Borderlands 2 and verify that health now regenerates twice as fast. If anything looks off, you can revert with:

```bash
python bl2cheat.py restore latest
```

That command restores the most recent backup automatically.

---

## Command Reference

Below is a compact yet exhaustive table of the commands shipped with the current release (v1.4.2). Each row lists the **command name**, **category**, **syntax**, and a brief **description**. For full details, run `python bl2cheat.py <command> --help`.

| Command | Category | Syntax | What it does |
|---------|----------|--------|--------------|
| `list` | General | `list [--section SECTION]` | Displays all current key/value pairs. Use `--section` to limit output to a specific ini section (e.g., `Engine`, `Game`). |
| `set` | General | `set <key> <value> [--dry-run]` | Assigns a new value to the specified key. Supports numeric, boolean, and string types. |
| `reset` | General | `reset <key>` | Restores the key to its original value from the backup. |
| `backup` | Maintenance | `backup [--name NAME]` | Creates a timestamped backup; optional `--name` adds a custom label. |
| `restore` | Maintenance | `restore <timestamp|latest>` | Replaces the active configuration with a previous backup. |
| `weapon.damage` | Weapon | `weapon.damage <weapon_name> <multiplier>` | Multiplies the base damage of the named weapon by the supplied factor. |
| `weapon.reload` | Weapon | `weapon.reload <weapon_name> <seconds>` | Sets a fixed reload time for the specified weapon. |
| `weapon.magsize` | Weapon | `weapon.magsize <weapon_name> <bullets>` | Changes the magazine capacity. |
| `enemy.health` | Enemy | `enemy.health <enemy_type> <multiplier>` | Scales health of a given enemy class. |
| `enemy.damage` | Enemy | `enemy.damage <enemy_type> <multiplier>` | Alters the damage output of the selected enemy. |
| `enemy.spawnrate` | Enemy | `enemy.spawnrate <area> <percentage>` | Adjusts how frequently enemies appear in a particular zone. |
| `player.health` | Player | `player.health <value>` | Sets the maximum health for the player character. |
| `player.shield` | Player | `player.shield <value>` | Sets the maximum shield capacity. |
| `player.regen_rate` | Player | `player.regen_rate <value>` | Controls the health regeneration per second. |
| `player.speed` | Player | `player.speed <multiplier>` | Multiplies movement speed. |
| `loot.rarity` | Loot | `loot.rarity <percentage>` | Increases the chance of rare items appearing globally. |
| `loot.drop_rate` | Loot | `loot.drop_rate <area> <percentage>` | Tweaks the overall drop rate for a specific map region. |
| `loot.black_market` | Loot | `loot.black_market <enabled|disabled>` | Enables or disables the Black Market vendor. |
| `graphics.fov` | Visual | `graphics.fov <degrees>` | Sets the field‑of‑view; values between 70 and 120 are safe. |
| `graphics.brightness` | Visual | `graphics.brightness <value>` | Adjusts screen brightness (0.0‑1.0). |
| `audio.master_volume` | Audio | `audio.master_volume <value>` | Controls the overall game volume. |
| `audio.music_volume` | Audio | `audio.music_volume <value>` | Sets music volume independently. |
| `audio.sfx_volume` | Audio | `audio.sfx_volume <value>` | Sets sound‑effects volume. |
| `debug.enable` | Debug | `debug.enable` | Turns on the built‑in debug console (useful for developers). |
| `debug.disable` | Debug | `debug.disable` | Turns off the debug console. |
| `profile.export` | Utility | `profile.export <filename>` | Saves the current configuration as a portable JSON profile. |
| `profile.import` | Utility | `profile.import <filename>` | Loads a previously exported profile, overwriting matching keys. |
| `log.show` | Utility | `log.show [--tail N]` | Prints the recent activity log; `--tail` limits lines shown. |
| `log.clear` | Utility | `log.clear` | Empties the log file (useful for fresh testing). |
| `help` | General | `help [command]` | Displays the help text for the whole tool or a specific command. |

> **Note:** All numeric arguments accept both integer and floating‑point formats. Boolean values can be expressed as `true/false`, `yes/no`, or `1/0`.

---
