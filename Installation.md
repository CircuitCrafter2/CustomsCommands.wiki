# Installation

## Requirements

- An [Endstone](https://endstone.dev) server (Bedrock Dedicated Server with Endstone) with Python plugin support.
- Version **0.4.1 or newer** of CustomsCommands on recent Endstone versions (earlier versions fail to load, see [Troubleshooting](Troubleshooting)).

## 1. Get the plugin

Download the `.whl` file (`endstone_customscommands-<version>-py3-none-any.whl`) from the repository's releases if one is published, or build it yourself:

```
git clone https://github.com/CircuitCrafter2/CustomCommands.git
cd CustomCommands
pip install build
python -m build --wheel
```

The wheel is created in the `dist/` folder.

## 2. Install it

1. Stop the server.
2. Copy the `.whl` file into the server's `plugins` folder.
3. Start the server.

On first start the plugin creates its **data folder**, `plugins/customscommands/`, with an example command, `/helloworld`:

| File / folder | Content |
|---|---|
| `config.json` | The settings. See [Configuration](Configuration). |
| `commands.json` | Your commands and their executions. |
| `lang/` | Translations: every text can be customised. See [Translations](Translations). |
| `exports/` | Files created by **Export**, and where **Import** reads from. See [Export and Import](Export-and-Import). |
| `backups/` | Automatic backups made before a reset or an import. |
| `data/usage.json` | Usage counters. See [Usage Limits](Usage-Limits). |

## 3. Check that it works

- The console shows **Welcome to CustomsCommands!**
- As an operator, type `/commands` in game: the Command Manager opens.

Operators have the manager permission by default. See [Permissions](Permissions) to give it to others.

## Upgrading from EasyAsCommands

1. **Remove** the old `endstone_easyascommands-*.whl` from `plugins`, then add the new file.
2. Your old `config/command_manager.json` is **moved automatically** into the new data folder the first time the plugin starts (it is renamed `command_manager.json.migrated`).
3. Permissions named `easyas.command.*` are converted automatically to `customscommands.command.*` during that move.
4. If you assigned the old permission names to groups or players in a permissions plugin, **update them by hand**.

## Updating CustomsCommands

Replace the old `.whl` with the new one and restart. Your configuration is kept. Cooldowns are reset (they only live in memory), usage limits are not (they are saved).

### Upgrading from 0.5 or earlier

The configuration used to live in `config/command_manager.json`. It is moved to `plugins/customscommands/` automatically, split into `config.json` (settings) and `commands.json` (commands). Nothing to do.
