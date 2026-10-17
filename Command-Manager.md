# Command Manager

Open it with `/commands` (permission `customscommands.command.manager`, operators by default).

The list shows your commands, a page at a time (`page_size` in [Configuration](Configuration)). The plugin's own commands (`commands`, `resetcommands`, `ccreload`) are never listed.

- **Add Command**: opens an empty editor.
- **Remove Command**: pick a command, then confirm **Yes** / **No**. Its executions are removed too.
- **Search**: type a part of a name or description to filter the list (case-insensitive). Leave it empty to show everything again.
- **Export / Import**: see [Export and Import](Export-and-Import).
- **Dependencies**: the state of the optional plugins CustomsCommands works with (StonePerms, MediaPlayer, PlaceholderAPI) and what they add. See [Integrations](Integrations).
- **« Previous page** / **Next page »**: appear when there is more than one page.
- **A command's button**: opens the editor (`Edit: <name>`).

## The editor

| Button | What it does |
|---|---|
| **Set Name** | The command's name: 1-32 letters, digits or `_`. Not `commands` or `resetcommands`, and not already used by another command or alias. |
| **Set Description** | One line, 256 characters max. Shown in Minecraft's command help. |
| **Manage Usages** | Syntax shown to players, e.g. `/reward <amount: int>`. Each usage must start with `/` followed by the name (or an alias). If empty, `/<name>` is used. |
| **Manage Aliases** | Other names for the command. Same rules as names. |
| **Manage Permissions** | Who may use it: **Add Permission**, **Add Specific Permission** (adds `customscommands.custom.<name>`), **Remove Permission**, or click one to edit it. See [Permissions](Permissions). |
| **Set Cooldown** | Seconds between two uses per player (`0` = none, 86400 max). See [Conditions and Cooldowns](Conditions-and-Cooldowns). |
| **Set Usage Limit** | How many times each player may use it. See [Usage Limits](Usage-Limits). |
| **Manage Arguments** | Allowed values or number ranges for the arguments. See [Argument Rules](Argument-Rules). |
| **Manage Conditions** | Tests that must pass before the command runs. |
| **Functionality** | What the command does. See [Execution Types](Execution-Types). Set the name first. |
| **Reset Usage Counts** | Only when editing an existing command: clears its usage counters. |
| **Submit** | Validates and saves everything, then reloads the server. |

If something is invalid, Submit shows the reason in chat and saves nothing. The most common messages are listed in [Troubleshooting](Troubleshooting).

## Renaming a command

When you change a command's name and press **Submit**, the usages that start with the old name and its specific permission (`customscommands.custom.<old name>`) are renamed too. Executions, cooldown and conditions follow the new name. Permissions you assigned to the old node in a permissions plugin must be renamed by hand.

## Leaving without saving

Closing a form (✕ or Esc) in the editor asks **Are you sure you want to exit without saving?** Choose **Yes, exit** to discard your changes or **No, keep editing**. Changes to usages, aliases, permissions, cooldown and conditions are only stored on **Submit**.

## Executions

**Functionality** lists the executions of the command. **Add Execution** and **Remove Execution** do what they say. When you add one, the types brought by other plugins are under **Dependencies »** (see [Integrations](Integrations)). **Click an execution** to open its menu:

- **Edit Content**: change its text.
- **Conditions (n)**: conditions for this line only. If they aren't all met, the line is skipped silently and the following ones still run. See [Conditions and Cooldowns](Conditions-and-Cooldowns).
- **Move Up / Move Down**: change the order (it matters, especially with `delay`).

The number in brackets after an execution in the list is how many conditions it has.

## What is saved immediately

Executions (**Functionality**, including their conditions and order) are written to the file as soon as you change them, and they apply to the very next use of the command.

The command definition (name, description, usages, aliases, permissions) is registered with Endstone when the plugin loads, so changing it needs a **reload**. Submit and Remove do it for you. If you edit the JSON file by hand, reload or restart the server yourself.

## Resetting

`/resetcommands` (permission `customscommands.command.reset`) restores the default configuration: **all your commands and executions are deleted**, only the example `/helloworld` remains. Your settings are kept.

It **asks for confirmation** first, and a **backup** of your commands is saved in `plugins/customscommands/backups/` (`commands-<date>-reset.json`). You can restore it with **Import** (mode *Replace everything*).
