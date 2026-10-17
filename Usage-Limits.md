# Usage Limits

Limit how many times **each player** may use a command, for good or per period. In the editor, choose **Set Usage Limit**.

| Field | Meaning |
|---|---|
| **Uses per player** | How many times a player may use the command. `0` removes the limit. |
| **Seconds before the counter resets** | `0` = the limit is for good. Otherwise the counter starts at the player's first use and resets that many seconds later. |

## Examples

- **One-time reward**: uses `1`, period `0`.
- **Three per day**: uses `3`, period `86400`.

## Messages

- For good: `You can't use this command anymore: the limit of 3 use(s) is reached.`
- With a period: `You have reached the limit of 3 use(s). Try again in 2h 5m.`

## How it works

- The counter is **per player and per command** and is saved in `plugins/customscommands/data/usage.json`, so it **survives restarts** (unlike [cooldowns](Conditions-and-Cooldowns)).
- A use is counted only when the command **really runs**: a command refused by an argument rule or a condition doesn't count.
- Players with the permission `customscommands.limit.bypass` (operators by default) ignore the limit.
- Renaming a command keeps its counters. In the editor of an existing command, **Reset Usage Counts** clears the counters of that command for everybody.
- Counters of deleted commands stay in `usage.json` and do no harm. Delete the file to clear everything (the server must be stopped, or use `/ccreload` afterwards).
- Limits: 1 to 1 000 000 uses, a period of 0 to 31 536 000 seconds (one year).

## In the JSON file

```json
{
  "limit": { "uses": 3, "period": 86400 }
}
```

The `limit` key goes in the command's entry in `commands.json`. Without it, or with `uses` missing, there is no limit.
