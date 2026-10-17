# Conditions and Cooldowns

Both are set per command, in the editor (**Manage Conditions**, **Set Cooldown**) or in the [JSON file](Configuration).

## Order of checks

When a player uses a command, the plugin checks, in this order:

1. **Cooldown**: still waiting? The player is told how long.
2. **[Usage limit](Usage-Limits)**: used up? The player is told.
3. **[Argument rules](Argument-Rules)**: an argument isn't allowed? The player is told.
4. **Conditions** of the command: all must be met, otherwise the player gets the condition's message.
5. **Rendering**: placeholders and arguments are validated, and the lines whose own conditions aren't met are left out.
6. Only then the cooldown **starts**, the usage counter goes up and the executions run.

So a refused command never consumes the cooldown or a use. If every line was left out, the player sees `Nothing happened.` and nothing is consumed.

## Cooldowns

- A whole number of seconds from `0` (none) to `86400`.
- **Per player and per command**. All aliases of a command share the same cooldown.
- Kept **in memory**: reset when the server restarts or reloads.
- The message is `Please wait <n>s before using this command again.`
- Players with the permission `customscommands.cooldown.bypass` ignore cooldowns (operators by default).

## Conditions

A command runs only if **every** condition is met. Each condition has a `type`, a `content` and an optional `message` (shown when it fails; default: `You can't use this command right now.`).

### `expression`

`<value> <operator> <value>`, with one of `==`, `!=`, `>=`, `<=`, `>`, `<`. Placeholders are allowed on both sides.

| Content | Meaning |
|---|---|
| `{score:kills} >= 5` | At least 5 kills. |
| `{health} > 10` | More than 10 health. |
| `{dimension} == Overworld` | Only in the Overworld. |
| `{0} == yes` | The first argument is `yes`. |

- If both sides are numbers, they are compared as numbers (`5` equals `5.0`).
- Otherwise only `==` and `!=` work, and they ignore upper/lower case. Using `>` or `<` on text gives `Only == and != can be used to compare text.`
- The operator comes from the condition you wrote, **never** from what a player types, so an argument like `1 > 0` can't change the test.

### `permission`

The player must have the permission node written in the content, for example `my.vip.kit`.

### Types from other plugins

Other plugins can add condition types (see [Developer API](Developer-API)); they appear in the **Type** list when you add a condition.

An **unknown type denies the command** (and logs an error), so a missing plugin never opens a door by accident.

## Conditions on one line

Each execution line can have its own conditions (click the execution, then **Conditions**). They use the same types and rules as the command's conditions, with one difference: **when they aren't met, the line is skipped silently** instead of cancelling the command, and the other lines still run. They are checked when the command starts, before any `delay`.

## Example

These two keys go inside a command's entry in `commands`:

```json
{
  "conditions": [
    { "type": "expression", "content": "{score:kills} >= 5", "message": "You need 5 kills first!" },
    { "type": "permission", "content": "my.vip.kit" }
  ],
  "cooldown": 60
}
```

## Limits

- Condition content and message: one line, 256 characters max.
- Conditions are saved when you press **Submit**. Cancelling an edit leaves them untouched.
