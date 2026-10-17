# Permissions

## The plugin's commands

| Command | Aliases | Permission | Default |
|---|---|---|---|
| `/commands` | `/cmds`, `/cmdmanager`, `/commandmanager` | `customscommands.command.manager` | operators |
| `/resetcommands` | `/resetcmds` | `customscommands.command.reset` | operators |
| `/ccreload` | `/customscommandsreload` | `customscommands.command.reload` | operators |

## Permissions you can put on your own commands

| Permission | Default | Meaning |
|---|---|---|
| `customscommands.command.all` | everyone | Anyone can use the command. |
| `customscommands.command.op` | operators | Only operators can use the command. |

You may also use **any other permission node**, for example one defined by another plugin. Allowed characters: letters, digits, `_`, `-` and `.`. Make sure the node is defined on your server (by a plugin or your permissions setup), so you know who actually has it.

If a command lists several permissions, see Endstone's documentation for how they combine.

## Specific permission per command

Every command can have **its own permission**: `customscommands.custom.` followed by the command's name in lowercase, for example:

```
customscommands.custom.helloworld
```

**Add it**

- In the manager: edit the command, **Manage Permissions → Add Specific Permission**. The command needs a valid name first. You can't add the same node twice.
- Or write the node in the command's `permissions` list in the [JSON file](Configuration).

**How it works**

- The plugin **declares** every `customscommands.custom.*` permission found in your commands, so Endstone knows it and gives it a predictable default.
- That default comes from the setting `custom_permission_default` (see [Configuration](Configuration)):
  - `"op"` (default): only operators have the permission until you grant it to a group or a player with your permissions plugin.
  - `"everyone"`: all players have it unless you remove it.
- Declarations are made when the plugin loads. After saving, the server reloads. If Endstone still doesn't know a new node, restart the server.

**Tips**

- To restrict a command to the players you choose, give it the specific permission **instead of** `customscommands.command.all` (which is for everyone). If you list several permissions on one command, how they combine is decided by Endstone, see its documentation.
- A node can be shared by several commands (for example `customscommands.custom.vip` added with **Add Permission**): any node starting with `customscommands.custom.` is declared the same way.
- Wildcards (`customscommands.custom.*`) are not declared by the plugin. Grant nodes one by one, unless your permissions plugin handles wildcards itself.
- Renaming a command renames its own specific node. Permissions you assigned to the old node in a permissions plugin must be renamed by hand.

## Other permissions

| Permission | Default | Meaning |
|---|---|---|
| `customscommands.cooldown.bypass` | operators | Ignores the cooldown of custom commands. |
| `customscommands.limit.bypass` | operators | Ignores the usage limit of custom commands. |

## Extra protection

Every action that changes the configuration (saving, removing, resetting, editing executions) checks `customscommands.command.manager` again, even if a form was already open.

## Upgrading from EasyAsCommands

`easyas.command.*` became `customscommands.command.*`. The configuration file is converted automatically, but permissions that you assigned to groups or players in a permissions plugin must be renamed by hand.
