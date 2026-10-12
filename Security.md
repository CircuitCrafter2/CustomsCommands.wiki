# Security

Commands that use the type `command` run as the **console**, with full privileges. What players type (`{0}`, `{1}`...) must never be able to change the structure of that command. CustomsCommands checks it before anything runs.

`player_command` lines are checked the same way, even though they run with the player's own rights.

## What is checked in an argument

| Refused | Why | Message |
|---|---|---|
| Quotes `"` and backslashes `\` | They could close a quoted value and add new words. | `Argument #N can't contain quotes or backslashes.` |
| Line breaks and control characters | They could start a second command. | `Argument #N contains forbidden control characters.` |
| More than 256 characters | Limits abuse. | `Argument #N is too long (256 characters max).` |
| Target selectors (`@a`, `@e`...) at the start of a word | `kill @e` would hit everything. | `Argument #N can't contain target selectors (@).` |
| Spaces **outside quotes** | They would split one value into several words. | `Argument #N can't contain spaces here (the command author must put the placeholder between quotes).` |
| A missing argument | The command would be incomplete. | `Missing argument #N.` |

The `§` character is **removed** (not refused) from every value, so nobody can forge colors in chat.

## What is checked in the template

- A placeholder can't be the command name: a template like `{0} now` is refused with `This command is misconfigured: a placeholder can't be used as the command name.`
- Placeholders are replaced in **one pass**: an argument can't contain another placeholder that gets expanded.

## Quoting rule

Put a placeholder between double quotes in the template if players may type several words:

```
say "{0}"
```

`{player}` is quoted automatically when a name contains spaces.

## Allowing selectors

If you really need players to pass `@a`, `@p`... set `"allow_selectors": true` in [Configuration](Configuration). Remember that the command then runs as the console on whatever the selector matches.

## When you save a command

The manager refuses:

- invalid names or aliases, reserved names (`commands`, `resetcommands`) and duplicates;
- usages that don't start with `/` plus the command's name or an alias, or that span several lines;
- invalid permission nodes, invalid cooldowns, malformed conditions;
- execution content that is empty, multi-line, longer than 512 characters, or a `delay` that isn't a number between 0 and 3600.

## Who can change things

Saving, removing and resetting commands, and editing executions, re-check the manager permission each time. See [Permissions](Permissions).

## Other plugins

Automatic discovery of integrations in other plugins' files is **disabled by default**. Plugins should register explicitly. See [Developer API](Developer-API).

## Your responsibility

The plugin can't know what every Minecraft command does. A `command` line is powerful by design: only write lines you trust, restrict who can use the command with permissions and conditions, and prefer fixed values over player-chosen ones.
