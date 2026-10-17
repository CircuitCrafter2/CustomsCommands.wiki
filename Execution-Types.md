# Execution Types

A command's **functionality** is a list of lines. Each line has a **type** and a **content**. Lines run from top to bottom.

Before anything runs, **every line is rendered and checked** (placeholders replaced, arguments validated). If one line is refused, **nothing is executed**, not even the lines before it.

Each line can also have its **own conditions** and the lines can be **reordered**: see [Command Manager](Command-Manager) and [Conditions and Cooldowns](Conditions-and-Cooldowns).

## Built-in types

| Type | What it does | Example content |
|---|---|---|
| `command` | Runs a server command **as the console**. | `give "{player}" diamond {1}` |
| `player_command` | Runs a command **as the player**, with the player's own permissions. | `spawn` |
| `message` | Sends a chat message to the player. | `§aHello {player}!` |
| `broadcast` | Sends a chat message to everyone. | `{player} used the command` |
| `title` | Shows a title. Put a subtitle after `\|`. | `Welcome\|{player}` |
| `popup` | Shows a popup above the hotbar. | `Hello {player}` |
| `delay` | Waits N seconds before the **following** lines. | `5` |

Plugins that CustomsCommands works with add their own types, listed under **Dependencies »** when you add an execution:

| Plugin | Types |
|---|---|
| StonePerms | `stoneperms_group_add`, `stoneperms_group_remove`, `stoneperms_permission_set`, `stoneperms_permission_unset`, `stoneperms_promote` |
| MediaPlayer | `media_play`, `media_pause`, `media_resume`, `media_stop` |

See [Integrations](Integrations). Other plugins can add types too (see [Developer API](Developer-API)); they appear after the built-in ones, or under **Dependencies »** if they declare a group.

## `command` or `player_command`?

- `command` runs with **console privileges**: it can do anything. Use it for things players aren't allowed to do themselves (`give`, `tp` to a fixed place...). Player input in it is validated strictly, see [Security](Security).
- `player_command` runs with the **player's own rights**. Use it to trigger another plugin's command for the player (a `/spawn` provided by another plugin, for example). It is validated as strictly as `command`.

## `delay`

The content is a number of seconds, from `0` to `3600` (fractions allowed, for example `0.5`). The lines **after** the delay run later, the lines before run immediately. A delay as the last line does nothing.

```
message : §eTeleporting in 5 seconds...
delay   : 5
command : tp "{player}" 0 100 0
```

Good to know:

- Placeholders are replaced **when the command is used**, not after the wait. `{x}` always means where the player stood at the start.
- If the player has left when the delay ends, lines that need the player (`message`, `title`, `player_command`...) will fail and the error is logged.
- A server reload cancels pending delays.

## `title`

`Title|Subtitle`. Everything before the first `|` is the title, the rest is the subtitle. The subtitle is optional.

## Formatting codes

You can use `§` color codes in the **content you write** (`§a` green, `§c` red, `§l` bold...). The `§` character is always removed from **values typed by players**, so nobody can forge colors in chat. See [Security](Security).

## Limits

- One line of up to 512 characters.
- A `delay` must be a number between 0 and 3600.
