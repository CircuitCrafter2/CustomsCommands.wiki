# Command Manager

Open it with `/commands` (permission `customscommands.command.manager`, operators by default).

The list shows your commands. The plugin's own commands (`commands`, `resetcommands`) are never listed.

- **Add Command**: opens an empty editor.
- **Remove Command**: pick a command, then confirm **Yes** / **No**. Its executions are removed too.
- **A command's button**: opens the editor (`Edit: <name>`).

## The editor

| Button | What it does |
|---|---|
| **Set Name** | The command's name: 1-32 letters, digits or `_`. Not `commands` or `resetcommands`, and not already used by another command or alias. |
| **Set Description** | One line, 256 characters max. Shown in Minecraft's command help. |
| **Manage Usages** | Syntax shown to players, e.g. `/reward <amount: int>`. Each usage must start with `/` followed by the name (or an alias). If empty, `/<name>` is used. |
| **Manage Aliases** | Other names for the command. Same rules as names. |
| **Manage Permissions** | Who may use it. See [Permissions](Permissions). |
| **Set Cooldown** | Seconds between two uses per player (`0` = none, 86400 max). See [Conditions and Cooldowns](Conditions-and-Cooldowns). |
| **Manage Conditions** | Tests that must pass before the command runs. |
| **Functionality** | What the command does. See [Execution Types](Execution-Types). In the *Add* editor, set the name first. |
| **Submit** | Validates and saves everything, then reloads the server. |

If something is invalid, Submit shows the reason in chat and saves nothing. The most common messages are listed in [Troubleshooting](Troubleshooting).

## Leaving without saving

Closing a form (✕ or Esc) in the editor asks **Are you sure you want to exit without saving?** Choose **Yes, exit** to discard your changes or **No, keep editing**. Changes to usages, aliases, permissions, cooldown and conditions are only stored on **Submit**.

## What is saved immediately

Executions (**Functionality**) are written to the file as soon as you add, edit or remove them, and they apply to the very next use of the command.

The command definition (name, description, usages, aliases, permissions) is registered with Endstone when the plugin loads, so changing it needs a **reload**. Submit and Remove do it for you. If you edit the JSON file by hand, reload or restart the server yourself.

## Resetting

`/resetcommands` (permission `customscommands.command.reset`) restores the default configuration: **all your commands and executions are deleted**, only the example `/helloworld` remains. Your `settings` are kept. There is no confirmation.
