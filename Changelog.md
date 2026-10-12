# Changelog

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
