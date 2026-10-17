# Placeholders

Placeholders are replaced in the content of every execution line and in `expression` conditions.

| Placeholder | Value |
|---|---|
| `{player}` | Name of the player who used the command. |
| `{0}`, `{1}`, `{2}`... | The command's arguments. `{0}` is the **first** one. |
| `{score:objective}` | The player's score in that scoreboard objective. |
| `{x}` `{y}` `{z}` | The player's block coordinates (whole numbers). |
| `{dimension}` | Dimension name, for example `Overworld`. |
| `{gamemode}` | Game mode in lowercase, for example `survival`. |
| `{health}` | The player's health, rounded. |
| `{ping}` | The player's ping. |
| `{online}` | Number of players online. |
| `{uuid}` | The player's unique id. |
| `{time}` | Server time, `HH:MM`. |
| `{date}` | Server date, `YYYY-MM-DD`. |
| `{random:min:max}` | A random whole number between `min` and `max`, both included. |

Other plugins can register more placeholders (see [Developer API](Developer-API)), and if **PlaceholderAPI for Endstone** is installed, its `{identifier:params}` placeholders work too (see [Integrations](Integrations)).

## Rules

- **Single pass.** A replaced value is never scanned again: an argument containing `{player}` stays `{player}`.
- **Unknown placeholders are left untouched**, so text such as JSON (`{"rawtext":[...]}`) in a command isn't damaged.
- **A missing argument stops the command** with `Missing argument #N.` (before anything runs).
- **A missing scoreboard objective** leaves `{score:...}` unchanged and writes a warning in the console.
- `{random:min:max}` needs two whole numbers, `min` not greater than `max`, each at most 1 000 000 000 in absolute value.
- `{health}`, `{ping}`, `{gamemode}`, `{x}`, `{y}`, `{z}`, `{dimension}` and `{uuid}` depend on your Endstone version. If one isn't available, the player gets `{health} isn't available on this server version.` and nothing runs.

## Using placeholders in server commands

Values that players type are checked before they go into a `command` or `player_command` line. The main rule concerns **spaces**:

| Template | Argument typed | Result |
|---|---|---|
| `give "{player}" diamond {1}` | `Steve`, `5` | Works. |
| `say {0}` | `hello` | Works. |
| `say {0}` | `hello there` | **Refused**: spaces outside quotes. |
| `say "{0}"` | `hello there` | Works: the placeholder is between quotes. |

`{player}` is quoted for you if the player's name contains spaces and the placeholder is not already between quotes.

Details and the other checks (quotes, selectors, control characters, length) are on the [Security](Security) page.
