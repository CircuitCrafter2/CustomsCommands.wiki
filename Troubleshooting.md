# Troubleshooting

## The plugin doesn't load

| Symptom | Cause and fix |
|---|---|
| `ModuleNotFoundError: No module named 'endstone._internal'` | CustomsCommands older than **0.4.1** on a recent Endstone. Update the plugin. |
| An error about `api_version` | The plugin's declared API version doesn't suit your Endstone version. Open an issue with your Endstone version and the log line. |
| The old EasyAsCommands conflicts | Remove `endstone_easyascommands-*.whl` from `plugins`. |
| `Failed to decode JSON` in the console | Your `commands.json` or `config.json` (in `plugins/customscommands/`) is invalid. A copy was saved with a `.bak` ending. See [Configuration](Configuration). |
| Texts show as `ui.button.submit` or similar | The default language file is missing from the plugin: reinstall the `.whl`. Or you misspelled a key in your own language file, see [Translations](Translations). |
| My old configuration isn't loaded | It moves to `plugins/customscommands/` on the first start of 0.6+, and the old file becomes `config/command_manager.json.migrated`. If `plugins/customscommands/commands.json` already existed, it is used instead. |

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
| `Argument #N must be one of: ...` / `... must be a number between X and Y.` / `... must be a number.` | An [argument rule](Argument-Rules) is not respected. |
| `You can't use this command anymore: the limit of N use(s) is reached.` / `... Try again in 2h 5m.` | A [usage limit](Usage-Limits). |
| `This command needs the plugin <name>, which isn't available on this server.` | The command uses a [dependency](Integrations) that isn't installed, is turned off in `config.json`, or couldn't start (see **Command Manager → Dependencies** and the console). |
| `The <name> command didn't work. Please tell an admin.` | The other plugin refused the command. For MediaPlayer, compare the templates in `config.json` with its real `/mpm` usages printed in the console at startup. |
| `Invalid group name 'x'` / `Invalid permission node` / `Invalid song name` ... | A value given to a StonePerms or MediaPlayer execution is not allowed. See [Integrations](Integrations). |
| `Nothing happened.` | Every execution line was skipped because its own conditions weren't met. |
| `This command is misconfigured. Please tell an admin ...` | A restriction in the JSON file has an invalid value, see the console and [Configuration](Configuration). |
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
| `Set a name for the command first.` / `Fix the command's name first (letters, digits and '_').` | **Add Specific Permission** needs a valid name. |
| `Invalid content. Expected: <group> [duration] ...` | The content of a StonePerms execution doesn't follow its syntax. See [Integrations](Integrations). |
| `The command already has '<node>'.` | The specific permission is already in the list. |
| `Invalid argument rule.` / `Invalid argument number...` / `Invalid choices...` / `Invalid range...` | Fix the [argument rule](Argument-Rules). |
| `Invalid usage limit: ...` | Uses from 1 to 1 000 000, period from 0 to 31 536 000 seconds. See [Usage Limits](Usage-Limits). |
| `That file isn't a valid commands file.` / `That file is too big to import.` | See [Export and Import](Export-and-Import). |
| `Nothing was imported (N command(s) skipped).` | Every command of the file was invalid or already existed. Chat lists the first reasons. |
| `No file to import: put .json files in the exports folder.` | Copy the file into `plugins/customscommands/exports/`. |

## A specific permission has no effect

Check that the node is spelled `customscommands.custom.<name>` (lowercase), that you granted it to the player or group in your permissions plugin (the default is operators only, see `custom_permission_default`), and that the server was reloaded or restarted after saving.

## A command works for me but not for others

Check the command's permissions. Operators bypass many restrictions, so test with a normal player. See [Permissions](Permissions).

## Still stuck?

Open an issue on the repository with: your Endstone version, the plugin version, the relevant console lines, and the command's JSON (without private data).
