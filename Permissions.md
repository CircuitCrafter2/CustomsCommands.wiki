# Permissions

## The plugin's commands

| Command | Aliases | Permission | Default |
|---|---|---|---|
| `/commands` | `/cmds`, `/cmdmanager`, `/commandmanager` | `customscommands.command.manager` | operators |
| `/resetcommands` | `/resetcmds` | `customscommands.command.reset` | operators |

## Permissions you can put on your own commands

| Permission | Default | Meaning |
|---|---|---|
| `customscommands.command.all` | everyone | Anyone can use the command. |
| `customscommands.command.op` | operators | Only operators can use the command. |

You may also use **any other permission node**, for example one defined by another plugin. Allowed characters: letters, digits, `_`, `-` and `.`. Make sure the node is defined on your server (by a plugin or your permissions setup), so you know who actually has it.

If a command lists several permissions, see Endstone's documentation for how they combine.

## Other permissions

| Permission | Default | Meaning |
|---|---|---|
| `customscommands.cooldown.bypass` | operators | Ignores the cooldown of custom commands. |

## Extra protection

Every action that changes the configuration (saving, removing, resetting, editing executions) checks `customscommands.command.manager` again, even if a form was already open.

## Upgrading from EasyAsCommands

`easyas.command.*` became `customscommands.command.*`. The configuration file is converted automatically, but permissions that you assigned to groups or players in a permissions plugin must be renamed by hand.
