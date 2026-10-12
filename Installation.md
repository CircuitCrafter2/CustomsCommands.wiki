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

On first start the plugin creates `config/command_manager.json` (in the server's working folder) with an example command, `/helloworld`.

## 3. Check that it works

- The console shows **Welcome to CustomsCommands!**
- As an operator, type `/commands` in game: the Command Manager opens.

Operators have the manager permission by default. See [Permissions](Permissions) to give it to others.

## Upgrading from EasyAsCommands

1. **Remove** the old `endstone_easyascommands-*.whl` from `plugins`, then add the new file.
2. Your `config/command_manager.json` is reused as is.
3. Permissions named `easyas.command.*` are converted automatically to `customscommands.command.*` in that file the first time it is loaded.
4. If you assigned the old permission names to groups or players in a permissions plugin, **update them by hand**.

## Updating CustomsCommands

Replace the old `.whl` with the new one and restart. Your configuration is kept. Cooldowns are reset (they only live in memory).
