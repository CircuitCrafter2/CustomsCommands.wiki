# Troubleshooting

## The plugin doesn't load

| Symptom | Cause and fix |
|---|---|
| `ModuleNotFoundError: No module named 'endstone._internal'` | CustomsCommands older than **0.4.1** on a recent Endstone. Update the plugin. |
| An error about `api_version` | The plugin's declared API version doesn't suit your Endstone version. Open an issue with your Endstone version and the log line. |
| The old EasyAsCommands conflicts | Remove `endstone_easyascommands-*.whl` from `plugins`. |
| `Failed to decode JSON` in the console | Your `config/command_manager.json` is invalid. A copy was saved as `command_manager.json.bak`. See [Configuration](Configuration). |

## A new command doesn't appear

The manager reloads the server after **Submit**, and Endstone registers commands when the plugin loads. If the command is still missing:

1. Check the console for errors.
2. Restart the server.
3. Make sure no other command or alias uses the same name.

If you edited the JSON file by hand, reload or restart the server too.

## Messages players may see

| Message | Meaning and fix |
|---|---|
| `Please wait <n>s before using this command again.` | Cooldown. See [Conditions and Cooldowns](Conditions-and-Cooldowns). |
| `You can't use this command right now.` | A condition failed and has no custom message. |
| `Missing argument #N.` | The template uses `{N-1}` but the player typed fewer arguments. |
| `Argument #N can't contain spaces here ...` | Put the placeholder between quotes: `"{0}"`. |
| `Argument #N can't contain quotes or backslashes.` | Refused for security. |
| `Argument #N can't contain target selectors (@).` | Enable `allow_selectors` if you want this. |
| `Argument #N contains forbidden control characters.` / `... is too long ...` | Refused for security. |
| `This command is misconfigured: a placeholder can't be used as the command name.` | The line starts with a placeholder. Write the command name in the template. |
| `Only == and != can be used to compare text.` | An `expression` condition compares text with `>`, `<`, `>=` or `<=`. |
| `Invalid placeholder '{random:...}': use {random:min:max}.` | Fix the numbers. |
| `{health} isn't available on this server version.` | That placeholder isn't supported by your Endstone version. |
| `This command doesn't have any functionality yet.` | Add an execution in **Functionality**. |
| `An error occurred while executing the command.` | A line failed. The console has the details. |

## Messages admins may see when saving

| Message | Fix |
|---|---|
| `Invalid name: use 1-32 letters, digits or underscores` | Remove spaces and special characters. |
| `'<name>' is reserved by the plugin.` | Don't use `commands` or `resetcommands`. |
| `A command named '<name>' already exists.` / `The alias '<alias>' is already in use.` | Choose another name. |
| `Invalid usage '<usage>': it must start with '/<name>'...` | Start the usage with `/` and the command name or an alias. |
| `Invalid permission '<node>'` | Use letters, digits, `_`, `-` and `.` only. |
| `Invalid cooldown` | A whole number from 0 to 86400. |
| `Invalid condition: use '<value> <operator> <value>'...` | An `expression` needs one of `==`, `!=`, `>=`, `<=`, `>`, `<`. |
| `A delay must be a number of seconds.` / `... between 0 and 3600 seconds.` | Fix the delay content. |
| `The content must be a single line of 512 characters max.` | Shorten it or split it into several lines. |
| `You don't have permission to manage commands.` | You lack `customscommands.command.manager`. |

## A command works for me but not for others

Check the command's permissions. Operators bypass many restrictions, so test with a normal player. See [Permissions](Permissions).

## Still stuck?

Open an issue on the repository with: your Endstone version, the plugin version, the relevant console lines, and the command's JSON (without private data).
