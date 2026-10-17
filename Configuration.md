# Configuration

Everything lives in the plugin's data folder, `plugins/customscommands/` (next to the `plugins` folder of the server's working directory):

| File / folder | Content |
|---|---|
| `config.json` | The settings. |
| `commands.json` | Your commands and their executions. The in-game manager edits it, you can edit it by hand too. |
| `lang/` | Translations. See [Translations](Translations). |
| `exports/` | Exported command files. See [Export and Import](Export-and-Import). |
| `backups/` | Automatic backups (the last 20 are kept). |
| `data/usage.json` | Usage counters. See [Usage Limits](Usage-Limits). |

## `config.json` (settings)

```json
{
    "language": "en_US",
    "page_size": 8,
    "allow_selectors": false,
    "auto_discover_integrations": false,
    "custom_permission_default": "op",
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

| Key | Default | Description |
|---|---|---|
| `language` | `"en_US"` | The language file used for every text (`lang/<language>.json`). See [Translations](Translations). |
| `page_size` | `8` | Commands per page in the manager, from 3 to 20. |
| `allow_selectors` | `false` | Lets players pass target selectors (`@a`, `@e`...) as arguments. See [Security](Security). |
| `auto_discover_integrations` | `false` | Scans other plugins' `.whl` files for legacy integrations. Invasive, leave it off. See [Developer API](Developer-API). |
| `custom_permission_default` | `"op"` | Who has the specific permissions (`customscommands.custom.<command>`) by default: `"op"` (operators only) or `"everyone"`. Needs a reload. See [Permissions](Permissions). |

| `integrations` | see above | Turns the optional plugins on or off and holds the MediaPlayer command templates. See [Integrations](Integrations). A restart is needed. |

Invalid values are reset to their default. Missing keys are added.

## `commands.json`

```json
{
  "commands": {
    "daily": {
      "description": "Claim your hourly reward.",
      "usages": ["/daily"],
      "aliases": [],
      "permissions": ["customscommands.command.all"],
      "cooldown": 3600,
      "limit": { "uses": 3, "period": 86400 },
      "arguments": [
        { "index": 0, "type": "choices", "values": ["diamond", "emerald"] }
      ],
      "conditions": [
        { "type": "expression", "content": "{score:kills} >= 5", "message": "You need 5 kills first!" }
      ]
    }
  },
  "functions": {
    "daily": [
      { "type": "message", "content": "§aHere is your reward, {player}!" },
      {
        "type": "command",
        "content": "give \"{player}\" diamond 3",
        "conditions": [ { "type": "permission", "content": "my.vip.kit" } ]
      }
    ]
  }
}
```

### `commands`

One entry per command, keyed by the command name.

| Key | Type | Description |
|---|---|---|
| `description` | text | One line, 256 characters max. |
| `usages` | list of text | Each starts with `/` then the name or an alias. |
| `aliases` | list of text | Other names (letters, digits, `_`). |
| `permissions` | list of text | Permission nodes (letters, digits, `_`, `-`, `.`). |
| `cooldown` | whole number | Seconds per player, `0` to `86400`. Optional. See [Conditions and Cooldowns](Conditions-and-Cooldowns). |
| `limit` | object | `{ "uses": N, "period": seconds }`. Optional. See [Usage Limits](Usage-Limits). |
| `arguments` | list | Rules limiting the arguments. Optional. See [Argument Rules](Argument-Rules). |
| `conditions` | list | Optional. Each item has `type`, `content` and an optional `message`. See [Conditions and Cooldowns](Conditions-and-Cooldowns). |

### `functions`

One list per command name. Each item has a `type` and a `content`, and optionally its own `conditions` (the line is skipped when they aren't met). See [Execution Types](Execution-Types).

## Editing by hand

- The files must be valid JSON. Missing keys are added automatically.
- **Executions, cooldowns, limits, argument rules, conditions and settings** are read each time a command is used: your changes apply immediately (use `/ccreload` for the language).
- **The command definition** (name, description, usages, aliases, permissions) and the **declaration of specific permissions** are registered with Endstone when the plugin loads: **reload or restart** the server after changing them (this includes `custom_permission_default`).
- If you type an invalid value for a restriction (for example `"cooldown": "5"`, or a `limit` without `uses`), the command is **refused** with `This command is misconfigured...` and the details are written in the server console. A restriction that can't be read never lets a command through.
- Changes you make in the files while the server runs can be overwritten by the in-game manager if it still holds older data, so avoid using both at the same time.

## `/ccreload`

`/ccreload` (permission `customscommands.command.reload`, operators by default, also usable from the console) reloads the **language** and the **usage counters**. Settings and executions are already read on each use. Commands themselves need a server reload.

## If a file is broken

If `commands.json` or `config.json` isn't valid JSON, the plugin saves a copy next to it with a `.bak` ending, logs an error and runs with the defaults **in memory**. The broken file is not overwritten until you save something from the manager, so fix it (or restore the `.bak`) first.

## Names from older versions

Permissions named `easyas.command.*` are converted to `customscommands.command.*`, both when the old configuration is moved and when a file is imported.
