# Examples

Each recipe shows the command (editor values) and its executions. Replace names and values as you like.

## Hourly reward

- Name `daily`, usage `/daily`, permission `customscommands.command.all`
- Cooldown: `3600`

| Type | Content |
|---|---|
| `message` | `§aHere is your reward, {player}!` |
| `command` | `give "{player}" diamond 3` |

## Kill shop

- Name `buy`, usage `/buy`
- Condition `expression`: `{score:kills} >= 5`, message `You need 5 kills.`

| Type | Content |
|---|---|
| `command` | `scoreboard players remove "{player}" kills 5` |
| `command` | `give "{player}" golden_apple 1` |
| `message` | `§aPurchase complete!` |

The objective `kills` must exist on your server.

## Teleport with a countdown

- Name `warp`, usage `/warp`, cooldown `30`

| Type | Content |
|---|---|
| `message` | `§eTeleporting in 5 seconds...` |
| `delay` | `5` |
| `command` | `tp "{player}" 0 100 0` |
| `title` | `Welcome\|{player}` |

## Lucky roll

- Name `lucky`, usage `/lucky`, cooldown `10`

| Type | Content |
|---|---|
| `broadcast` | `§6{player} rolled {random:1:100}!` |

## Give an item chosen by the player

- Name `getitem`, usage `/getitem <item: str> <amount: int>`
- Condition `expression`: `{1} <= 16`, message `Maximum 16 items.`

| Type | Content |
|---|---|
| `command` | `give "{player}" {0} {1}` |

The item name can't contain spaces, quotes or selectors, so a player can't sneak extra words into the `give` command. See [Security](Security).

> **Careful:** this lets players ask for **any** item, because `give` runs as the console. For a real server, offer fixed items instead (one command per item) or add conditions.

## Say something as the server

- Name `shout`, usage `/shout <text: str>`

| Type | Content |
|---|---|
| `command` | `say "{0}"` |

Players must put several words between quotes: `/shout "hello everyone"`. The placeholder is between quotes in the template, so spaces are accepted. Depending on the command, the quotes may be displayed in the output: test it on your server.
