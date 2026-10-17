# Quick Start

This tutorial creates a `/daily` command that gives a reward once an hour per player. You need operator rights.

## 1. Open the manager

Type `/commands` (aliases: `/cmds`, `/cmdmanager`, `/commandmanager`). The form lists **Add Command**, **Remove Command**, **Search**, **Export / Import**, then one button per existing command (a page at a time).

## 2. Create the command

Choose **Add Command**. A menu with these buttons opens:

`Set Name` · `Set Description` · `Manage Usages` · `Manage Aliases` · `Manage Permissions` · `Set Cooldown` · `Set Usage Limit` · `Manage Arguments` · `Manage Conditions` · `Functionality` · `Submit`

1. **Set Name** → `daily` (letters, digits and `_` only).
2. **Set Description** → `Claim your hourly reward.`
3. **Manage Usages** → **Add Usage** → `/daily`. If you leave the list empty, `/daily` is added for you.
4. **Manage Permissions** → **Add Permission** → `customscommands.command.all` (everyone can use it).
5. **Set Cooldown** → `3600` (seconds, per player).

## 3. Add what the command does

Choose **Functionality** (set the name first), then **Add Execution**:

1. Type **message**, content: `§aHere is your reward, {player}!`
2. Add another execution, type **command**, content: `give "{player}" diamond 3`

Executions run from top to bottom. They are saved immediately.

## 4. Save

Close the Functionality menu (you return to the edit menu) and choose **Submit**. The command is saved and the server reloads so Endstone registers it. See [Troubleshooting](Troubleshooting) if it doesn't show up.

## 5. Test it

Run `/daily`. Run it again right away: you get `Please wait 3600s before using this command again.` (the number counts down)

## Next steps

- More ideas: [Examples](Examples)
- Every menu in detail: [Command Manager](Command-Manager)
- What each action can do: [Execution Types](Execution-Types)
