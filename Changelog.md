# Changelog

## 1.0.0
- **Optional dependencies**, grouped under **Dependencies** in the editor, with a status screen (**Command Manager → Dependencies**): see [Integrations](Integrations).
  - **StonePerms**: `stoneperms_group_add`, `stoneperms_group_remove`, `stoneperms_permission_set`, `stoneperms_permission_unset`, `stoneperms_promote`. Every value is checked against a whitelist.
  - **MediaPlayer**: `media_play`, `media_pause`, `media_resume`, `media_stop`, with command templates configurable in `config.json`.
  - **PlaceholderAPI** now also reports its state there.
- New `integrations` setting to turn each one off.
- A dependency's values are checked before anything runs, so a refused value cancels the whole command. A command whose plugin isn't available explains it instead of failing silently.
- Developer API: `register_execution(..., group="My Plugin")` to appear under Dependencies.
- Stable release: argument rules, usage limits, translations, export/import, per-line conditions and the data folder from 0.6 are unchanged.

## 0.6.0
- **Data folder**: the plugin now keeps its files in `plugins/customscommands/` like any plugin (`config.json`, `commands.json`, `lang/`, `exports/`, `backups/`, `data/`). The old `config/command_manager.json` is moved there automatically.
- **Translations**: every message and UI text is a key in `lang/en_US.json`, customisable, with support for extra languages (`language` setting) and `/ccreload`.
- **Manager**: pagination (`page_size`), search, **Export / Import** (with validation and automatic backup), confirmation before `/resetcommands` (with backup).
- **Argument rules**: allowed values or number ranges for the arguments.
- **Usage limits**: per player, for good or per period, saved across restarts. Permission `customscommands.limit.bypass`.
- **Per-line conditions** and **reordering** of the executions.
- **PlaceholderAPI for Endstone** as an optional soft dependency: `{identifier:params}` placeholders in executions and conditions.
- **Specific permission per command** (`customscommands.custom.<command>`), setting `custom_permission_default`. Renaming a command also renames its usages and specific permission.
- New command `/ccreload`.
- Hand-edited invalid restrictions refuse the command instead of crashing or being ignored. Writes are atomic.
- `api_version` is now `0.11`.

## 0.5.0
- **Specific permission per command**: `customscommands.custom.<command>`, added with **Add Specific Permission** in **Manage Permissions**. All `customscommands.custom.*` nodes are declared automatically.
- New setting `custom_permission_default` (`"op"` or `"everyone"`).
- Renaming a command now also renames its usages and its specific permission.
- Adding a permission twice is ignored.

## 0.4.1
- Fixed the plugin failing to load on recent Endstone versions (`No module named 'endstone._internal'`). Imports now use the public `endstone` and `endstone.form` modules.

## 0.4.0
- **Cooldowns** per player and **conditions** (`expression`, `permission`) with custom messages.
- New execution types: `player_command`, `message`, `broadcast`, `title`, `popup`, `delay`.
- New placeholders: `{x}` `{y}` `{z}`, `{dimension}`, `{gamemode}`, `{health}`, `{ping}`, `{online}`, `{uuid}`, `{time}`, `{date}`, `{random:min:max}`.
- Developer API: `register_condition`, and `strict=True` for `register_execution`.
- The `§` character is removed from values typed by players.
- Permission `customscommands.cooldown.bypass`.

## 0.3.0
- Renamed the plugin to **CustomsCommands** (package `endstone_customscommands`). Permissions `easyas.command.*` became `customscommands.command.*` and are converted automatically.
- Fixed adding an execution of type `command`.
- Fixed command removal (wrong command removed, crash, "No" still deleting).
- Fixed `{score:...}` placeholders and missing objectives.
- Fixed shared state between the manager and the plugin, renaming a command, cancelled edits leaking into the saved data, and the missing **Functionality** button when adding a command.
- The `config` folder is created when missing, and an invalid JSON file is saved as `.bak`.
- Security: validation of arguments and of command definitions, permission re-checks on every change, automatic integration discovery off by default, explicit registration API.

## 0.2.0 and earlier
Original **EasyAsCommands** by palm1, on which this plugin is based.
