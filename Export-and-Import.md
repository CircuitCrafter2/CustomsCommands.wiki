# Export and Import

Share commands between servers or keep a copy of them. Open `/commands`, then **Export / Import**.

## Export

**Export all commands** writes a file in `plugins/customscommands/exports/`:

```
export-20261012-153000.json
```

It contains every command with its executions. It never contains your settings or usage counters. The chat tells you the file name.

## Import

1. Copy the file you want to import into `plugins/customscommands/exports/` (on the server that receives it).
2. Open `/commands`, **Export / Import**, **Import commands**.
3. Choose the file, then what to do with existing commands:

| Mode | Effect |
|---|---|
| **Add new commands only** | Commands whose name already exists are skipped. |
| **Overwrite commands with the same name** | The imported command replaces the existing one, with its executions. Other commands are kept. |
| **Replace everything** | All your commands are replaced by the file's content. |

The list shows the newest files first and also includes the automatic backups from `backups/`, so you can restore an earlier state that way.

## What happens during an import

- **Every command is validated** with the same rules as when you save a command in the editor (name, usages, aliases, permissions, cooldown, conditions, argument rules, usage limit) and so is every execution line. A command that doesn't pass is **skipped**, the others are imported.
- Execution types must exist on this server. A command using an unknown type (for example one added by a plugin you don't have) is skipped.
- Permissions named `easyas.command.*` are converted.
- Chat shows how many commands were imported and skipped, and the reason for the first few skipped ones.
- **A backup of your current commands is made first** in `plugins/customscommands/backups/` (`commands-<date>-import.json`), then the server reloads.
- Only a player with the manager permission can import. Files are only read from `exports/` and `backups/`, and a file larger than 2 MB is refused.

> **Only import files you trust.** An execution of type `command` runs as the console. The validation checks the format, not what your commands do.

## Backups

The plugin makes a backup before a **reset** and before an **import**. They are kept in `plugins/customscommands/backups/` and the last 20 are kept.
