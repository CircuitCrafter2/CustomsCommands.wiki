# Integrations

CustomsCommands can work with other plugins. They are all **optional**: the plugin runs without them (they are declared as soft dependencies), and each one can be turned off in `config.json`.

| Plugin | What it adds | Section |
|---|---|---|
| **PlaceholderAPI for Endstone** (`papi`) | `{identifier:params}` placeholders from other plugins. | [below](#placeholderapi-for-endstone-papi) |
| **StonePerms** (`stoneperms`) | Executions that manage the player's groups and permissions. | [below](#stoneperms) |
| **MediaPlayer** (`endstone_mediaplayer`) | Executions that play music (`.nbs` songs). | [below](#mediaplayer) |

## Where to find them in the editor

- **Command Manager → Dependencies** shows each plugin, whether it is **Active**, **Not installed**, **Disabled in config.json** or in **Error**, and which executions it brings.
- When you add an execution, the types of dependencies are **not** in the main list: they are under the **Dependencies »** button, grouped by plugin. A plugin that isn't active is not offered.

A command saved with a dependency's execution keeps working only while that plugin is active. Otherwise the player sees `This command needs the plugin StonePerms, which isn't available on this server.` and nothing runs.

## Turning an integration off

In `plugins/customscommands/config.json`:

```json
{
    "integrations": {
        "papi": { "enabled": true },
        "stoneperms": { "enabled": true },
        "mediaplayer": {
            "enabled": true,
            "run_as": "player",
            "commands": {
                "play": "mpm play {song}",
                "pause": "mpm pause",
                "resume": "mpm resume",
                "stop": "mpm stop"
            }
        }
    }
}
```

Invalid values are reset to these defaults. Changes apply after a server restart (the plugins are connected when CustomsCommands starts).

---

## StonePerms

[StonePerms](https://github.com/Daniel-Ric/StonePerms) is a permission system for Endstone (groups, tracks, temporary permissions). These executions run its documented `/stoneperms user <player> ...` commands for **the player who used your command**, as the console. The player is identified by their UUID.

| Type | Content | What it runs |
|---|---|---|
| `stoneperms_group_add` | `<group> [duration] [key=value ...]` | `parent add` (or `parent addtemp` with a duration) |
| `stoneperms_group_remove` | `<group> [key=value ...]` | `parent remove` |
| `stoneperms_permission_set` | `<node> [true\|false] [duration] [key=value ...]` | `permission set` (or `permission settemp` with a duration) |
| `stoneperms_permission_unset` | `<node> [key=value ...]` | `permission unset` |
| `stoneperms_promote` | `<track> [--dont-add-to-first] [key=value ...]` | `promote` along a track |

- **Duration**: `7d`, `2h30m`, `1w`... (units `s`, `m`, `h`, `d`, `w`).
- **key=value**: StonePerms contexts, for example `server=lobby`.
- Placeholders are allowed: `{0} 7d` takes the group from the first argument.
- The `true`/`false` value defaults to `true`.

**Every value is checked** against a strict whitelist before anything runs (letters, digits, `_`, `-` and `.`): spaces, quotes, `;`, line breaks or a leading `-` are refused. **Wildcard permissions (`*`) are refused** on purpose: use a StonePerms group for wide permissions. The check happens before the command runs, so a refused value cancels the whole command.

### Security: never let players choose what they receive

These executions give real power. If a player can type the group or the permission, they can give themselves anything. So:

- **Use fixed values**: `vip 30d`, not `{0}`.
- If the player must choose, add an [argument rule](Argument-Rules) with the **allowed values** only.
- Restrict the command with [conditions](Conditions-and-Cooldowns) (a score, a permission) and a [usage limit](Usage-Limits).

### Examples

**Buy VIP for 30 days** (`/buyvip`, condition `{score:coins} >= 100`):

| Type | Content |
|---|---|
| `command` | `scoreboard players remove "{player}" coins 100` |
| `stoneperms_group_add` | `vip 30d` |
| `message` | `§aYou are VIP for 30 days!` |

**Choose a rank among a few** (`/rank <name: str>`, rule: argument 1 allowed values `vip, mvp`):

| Type | Content |
|---|---|
| `stoneperms_group_add` | `{0} 7d` |

**Promote** (`/rankup`, cooldown 3600): `stoneperms_promote` with `staff`.

### Checking permissions and placeholders

- StonePerms resolves permissions for Endstone, so the [`permission` condition](Conditions-and-Cooldowns) works with the nodes you manage there.
- When **PlaceholderAPI** is installed, StonePerms registers its own `stoneperms` expansion automatically. See StonePerms' documentation for its identifiers, then use them as described [below](#placeholderapi-for-endstone-papi).

---

## MediaPlayer

[MediaPlayer](https://github.com/ReallocAll/endstone-mediaplayer) (`endstone_mediaplayer`) plays Note Block Studio songs (`.nbs`) from `plugins/endstone_mediaplayer/nbs/` and is controlled with `/mpm` commands.

| Type | Content | Effect |
|---|---|---|
| `media_play` | the song file name, e.g. `My Song.nbs` | Queues the song. |
| `media_pause` | none | Pauses the playback. |
| `media_resume` | none | Resumes it. |
| `media_stop` | none | Stops the playback. |

- The commands run **as the player** by default (`"run_as": "player"`), because the playback is personal. Use `"console"` if that works better with your setup.
- A song name starts with a letter or digit and may contain letters (accents included), digits, spaces and `. - _ ( ) [ ] & ' , +`. Quotes, slashes, `;` and `..` are refused. A name with spaces is put between quotes in the command. Placeholders are allowed (`{0}`), and for several words write `"{0}"` in the content.
- Executions that need no content (`media_pause`...) are added in one click.

### ⚠ Check the command templates

The exact `/mpm` syntax belongs to the MediaPlayer plugin. CustomsCommands builds the commands from **templates** in `config.json` (see above), and **the defaults are a best guess**. When MediaPlayer is detected, the console prints the real `/mpm` usages next to the templates in use so you can compare them. If they differ, change the templates, for example:

```json
{
    "commands": {
        "play": "mpm queue {song}",
        "pause": "mpm pause",
        "resume": "mpm resume",
        "stop": "mpm stop"
    }
}
```
(This goes inside `"integrations"` → `"mediaplayer"`.)

A template is a few words made of letters, digits, `_`, `-` and `.`; the only placeholder is `{song}`. If the plugin refuses a command, the player sees `The MediaPlayer command didn't work. Please tell an admin.`

---

## PlaceholderAPI for Endstone (`papi`)

[PlaceholderAPI for Endstone](https://pypi.org/project/endstone-papi/) is a framework where other plugins publish placeholders such as `{identifier:params}`. When it is installed, CustomsCommands lets you use them.

**Install**: put the PlaceholderAPI `.whl` in the `plugins` folder and restart. It needs a matching Endstone version (see its page). The server console shows `PlaceholderAPI found` when CustomsCommands detects it.

**Use**: write the placeholder anywhere you write a [placeholder](Placeholders): in the content of an execution, and in `expression` conditions.

```
message : Your balance: {vault:balance}
```
```
{vault:balance} >= 1000
```

**Rules**

- Our own placeholders always come first: `{player}`, `{0}`, `{score:...}`, `{random:...}`, `{x}`... are never sent to PlaceholderAPI.
- A placeholder that nobody can resolve is left exactly as written.
- The values from PlaceholderAPI are **checked like any other placeholder value** in server commands: no quotes, no selectors (unless allowed), spaces only between quotes. See [Security](Security).
- An error inside another plugin's expansion never breaks your command.

---

## Adding more

Other plugins can add their own execution types, placeholders and conditions with the [Developer API](Developer-API), and their types can appear under **Dependencies** too. If you'd like CustomsCommands to support another plugin natively (economy, ranks...), open an issue on the repository with the plugin's name and what you need.
