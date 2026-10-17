# Translations

Every message and every piece of UI text in CustomsCommands is a **key** in a language file, and every server owner can change them. There is no hard-coded wording to work around.

## Where the files are

`plugins/customscommands/lang/`

The first time the plugin starts it writes `en_US.json` there: a complete copy of the default English texts, ready to edit.

## Changing a text

1. Open `plugins/customscommands/lang/en_US.json`.
2. Change the value of a key, for example:
   ```json
   {
       "ui.button.submit": "Save and apply",
       "err.cooldown_wait": "Slow down! Wait {seconds}s."
   }
   ```
   (The file contains many more keys: only change the values you want.)
3. Run `/ccreload` (or restart the server).

## Adding another language

1. Create `plugins/customscommands/lang/fr_FR.json` (any name made of letters, like `fr_FR` or `de`).
2. Put **only the keys you translate** in it. Missing keys fall back to the English text.
3. In `plugins/customscommands/config.json`, set `"language": "fr_FR"`.
4. Run `/ccreload`.

The order of precedence is: your language file, then the packaged texts of that language, then your `en_US.json`, then the packaged English texts. A key that is missing everywhere is shown as the key itself (for example `ui.button.submit`), which makes a typo easy to spot.

## Parameters and colors

- `{name}` in a value is replaced by the plugin, for example `{seconds}` or `{name}`. Keep the parameters of the original text, you may move them anywhere. A `{...}` that is not a known parameter is left as is.
- `§` color codes work everywhere (`§a` green, `§c` red, `§l` bold, `§r` reset). Line breaks are `\n`.

## What the keys look like

| Prefix | Used for |
|---|---|
| `prefix`, `error_label` | The tag in front of chat messages and the word "Error". |
| `ui.title.*`, `ui.body.*`, `ui.button.*`, `ui.field.*`, `ui.option.*`, `ui.line.*`, `ui.hint.*` | The forms of the manager. |
| `msg.*` | Confirmation messages. |
| `err.*` | Errors shown to players and admins. |
| `val.*` | Reasons why a command is refused when you save it. |
| `import.*` | Reasons why an imported command is skipped. |
| `dep.*` | The state names and descriptions shown on the Dependencies screen. |
| `cmd.*` | Descriptions of the plugin's own commands (restart needed). |

## Good to know

- Changes apply after `/ccreload`, except `cmd.*` (the command descriptions are registered when the plugin loads: restart the server).
- The text of the default `en_US.json` is written once. When a new version adds keys, they come from the packaged English texts automatically. If you want to see the new default wording of a key you customised, delete that line from your file.
- Console log lines (what the plugin writes in the server console) and the example values shown inside input fields (such as `say Hello, {0}!`) are not translated.
- The **content of your commands** (your messages, titles, etc.) is yours: write it in any language directly in the executions.
