# Argument Rules

Limit what players may type as an argument: a short list of allowed values, or a range of numbers. A command that breaks a rule does nothing and the player is told why.

In the editor, choose **Manage Arguments**.

## Types of rules

| Type | What it accepts | Example |
|---|---|---|
| **Allowed values** | One of the values you list (upper/lower case ignored). | `diamond, emerald, gold` |
| **Number range** | A number from the minimum to the maximum, both included. | `1` to `16` |

Each rule applies to one argument. **Argument number 1 is the first one typed after the command.**

## Messages

By default the player sees:

- `Argument #1 must be one of: diamond, emerald, gold.`
- `Argument #2 must be a number between 1 and 16.`
- `Argument #2 must be a number.`

You can set your own message for each rule. The defaults can also be translated, see [Translations](Translations).

## Good to know

- An argument the player didn't type is not checked by the rule (useful for optional arguments). Use `{N}` in an execution or an `expression` condition if you need to require it.
- Numbers must be real numbers: `nan`, `inf` and `1e999` are refused.
- A command can have several rules, including several on the same argument. Up to 20 rules per command.
- A list can hold up to 50 values of 64 characters.
- Rules are checked **after** the cooldown and the usage limit and **before** the conditions. See [Conditions and Cooldowns](Conditions-and-Cooldowns).
- These rules come on top of the [security checks](Security): a value still can't contain quotes or selectors.

## In the JSON file

In a command's entry in `commands.json`, `arguments` is a list. In the file, `index` starts at **0** (the first argument).

```json
{
  "arguments": [
    { "index": 0, "type": "choices", "values": ["diamond", "emerald", "gold"], "message": "Pick a gem." },
    { "index": 1, "type": "range", "min": 1, "max": 16 }
  ]
}
```

## Example: a safe `/getitem`

- Usage: `/getitem <item: str> <amount: int>`
- Rules: argument 1 allowed values `diamond, emerald, gold`; argument 2 range `1` to `16`
- Execution (`command`): `give "{player}" {0} {1}`

Players can only get these three items, 1 to 16 at a time, even though `give` runs as the console.
