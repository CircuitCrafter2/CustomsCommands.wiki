# CustomsCommands

**CustomsCommands** lets you create your own slash commands on an [Endstone](https://endstone.dev) Bedrock server, **entirely in game**, without writing any code.

> Based on [EasyAsCommands](https://github.com/palmmc/EasyAsCommands) by palm1.

## What you can do

- Create, edit and remove slash commands from an in-game UI (`/commands`).
- Give each command **usages**, **aliases** and **permissions**, including its own **specific permission** (`customscommands.custom.<command>`).
- Run several actions per command: server commands, messages, titles, broadcasts, delays...
- Use **placeholders** such as `{player}`, `{0}`, `{score:kills}`, `{x}`, `{random:1:10}`.
- Add **conditions** (`{score:kills} >= 5`), **cooldowns**, **usage limits** and **argument rules** (allowed values, number ranges).
- Customise **every text** of the plugin with translation files.
- **Export and import** commands between servers, with automatic backups.
- Stay safe: player input is validated before it reaches the console. See [Security](Security).
- Let other plugins add their own execution types, placeholders and conditions. See [Developer API](Developer-API).

## Where to start

| I want to... | Read |
|---|---|
| Install the plugin | [Installation](Installation) |
| Create my first command | [Quick Start](Quick-Start) |
| Understand every menu | [Command Manager](Command-Manager) |
| See ready-to-use recipes | [Examples](Examples) |
| Know what each action does | [Execution Types](Execution-Types) |
| Use `{player}`, `{0}`, `{score:...}` | [Placeholders](Placeholders) |
| Restrict or rate-limit a command | [Conditions and Cooldowns](Conditions-and-Cooldowns), [Usage Limits](Usage-Limits), [Argument Rules](Argument-Rules) |
| Change the wording or translate | [Translations](Translations) |
| Move commands between servers | [Export and Import](Export-and-Import) |
| Use StonePerms, MediaPlayer or PlaceholderAPI | [Integrations](Integrations) |
| Edit the JSON file by hand | [Configuration](Configuration) |
| Set up permissions | [Permissions](Permissions) |
| Understand why an argument is refused | [Security](Security) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Integrate my own plugin | [Developer API](Developer-API) |
| See what changed | [Changelog](Changelog) |

## Quick example

A `/daily` command that is usable once an hour per player and gives 3 diamonds:

```json
{
  "commands": {
    "daily": {
      "description": "Claim your hourly reward.",
      "usages": ["/daily"],
      "aliases": [],
      "permissions": ["customscommands.command.all"],
      "cooldown": 3600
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
