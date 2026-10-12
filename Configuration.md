# Configuration

Everything is stored in one file: `config/command_manager.json`, in the server's working folder. The in-game manager edits it for you, but you can also edit it by hand.

## Structure

```json
{
  "settings": {
    "allow_selectors": false,
    "auto_discover_integrations": false
  },
  "commands": {
    "daily": {
      "description": "Claim your hourly reward.",
      "usages": ["/daily"],
      "aliases": [],
      "permissions": ["customscommands.command.all"],
      "cooldown": 3600,
      "conditions": [
        { "type": "expression", "content": "{score:kills} >= 5", "message": "You need 5 kills first!" }
      ]
    }
  },
  "functions": {
    "daily": [
      { "type": "message", "content": "§aHere is your reward, {player}!" },
      { "type": "command", "content": "give \"{player}\" diamond 3" }
    ]
  }
}
```

## `settings`

| Key | Default | Description |
|---|---|---|
| `allow_selectors` | `false` | Lets players pass target selectors (`@a`, `@e`...) as arguments. See [Security](Security). |
| `auto_discover_integrations` | `false` | Scans other plugins' `.whl` files for legacy integrations. Invasive, leave it off. See [Developer API](Developer-API). |

## `commands`

One entry per command, keyed by the command name.

| Key | Type | Description |
|---|---|---|
| `description` | text | One line, 256 characters max. |
| `usages` | list of text | Each starts with `/` then the name or an alias. |
| `aliases` | list of text | Other names (letters, digits, `_`). |
| `permissions` | list of text | Permission nodes (letters, digits, `_`, `-`, `.`). |
| `cooldown` | whole number | Seconds per player, `0` to `86400`. Optional, default `0`. |
| `conditions` | list | Optional. Each item has `type`, `content` and an optional `message`. See [Conditions and Cooldowns](Conditions-and-Cooldowns). |

## `functions`

One list per command name. Each item has a `type` and a `content`. See [Execution Types](Execution-Types).

## Editing by hand

- The file must be valid JSON. Missing `settings`, `commands` or `functions` keys are added automatically.
- **Executions, cooldowns, conditions and `allow_selectors`** are read each time a command is used: your changes apply immediately.
- **The command definition** (name, description, usages, aliases, permissions) is registered with Endstone when the plugin loads: **reload or restart** the server after changing it.
- Changes you make in the file while the server runs can be overwritten by the in-game manager if it still holds older data, so avoid using both at the same time.

## If the file is broken

If the file isn't valid JSON, the plugin saves a copy next to it as `command_manager.json.bak`, logs an error and runs with the default configuration **in memory**. The broken file is not overwritten until you save something from the manager, so fix it (or restore the `.bak`) first.

## Names from older versions

Permissions named `easyas.command.*` are converted to `customscommands.command.*` the first time the file is loaded.
