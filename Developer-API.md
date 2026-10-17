# Developer API

Your plugin can add its own **execution types**, **placeholders** and **condition types** to CustomsCommands. Once registered they show up in the in-game editor next to the built-in ones.

## Registering

CustomsCommands exposes three methods. Get the plugin and call them in your `on_enable`:

```python
from endstone.plugin import Plugin


class MyPlugin(Plugin):
    def on_enable(self) -> None:
        cc = self.server.plugin_manager.get_plugin("customscommands")
        if cc is None:
            self.logger.warning("CustomsCommands isn't installed, skipping integration.")
            return

        try:
            cc.register_execution("give_coins", self.give_coins)
            cc.register_placeholder("coins", self.get_coins)
            cc.register_condition("has_coins", self.has_coins)
        except ValueError as e:  # already registered, for example after a reload
            self.logger.info(f"CustomsCommands integration: {e}")

    def give_coins(self, player, content, args):
        ...  # content is the rendered text of the line

    def get_coins(self, player, args) -> str:
        return "42"

    def has_coins(self, player, content, args) -> bool:
        return True
```

> Use the plugin name shown in your server's plugin list for `get_plugin`. It is `customscommands` when the plugin is installed normally.

## Signatures

| Method | Callback | Returns |
|---|---|---|
| `register_execution(name, callback, strict=False)` | `callback(player, content, args)` | nothing |
| `register_placeholder(identifier, callback)` | `callback(player, args)` | `str` |
| `register_condition(name, callback)` | `callback(player, content, args)` | `bool` |

- `player` is the player who used the command, `args` the list of arguments they typed.
- For an execution, `content` is the line **after** placeholders were replaced.
- For a condition, `content` is the text saved in the condition (you decide how to read it).

## Rules

- **`group`**: `register_execution(name, callback, strict=False, group="My Plugin")` lists your type under **Dependencies »** in the editor, with the others from your plugin (letters, digits, spaces, `_` and `-`, 32 characters max).

- **Execution names**: `command` is reserved. Names must be unique.
- **Placeholder identifiers**: can't be `player`, a number, or start with `score:` or `random:`, and can't contain `{` or `}`. They must be unique.
- **Condition names**: must be unique. If a condition's callback raises an error, the command is **denied** and the error is logged.
- Registering a name twice raises `ValueError`: catch it if your plugin can be reloaded.
- Registrations live in memory: register again after each load.

## Strict rendering

By default the content of your execution is filled in **without validating** player input, because your plugin knows what it does with it. If your execution runs its content **as a server command**, register it with `strict=True`:

```python
cc.register_execution("run_as_console", self.run, strict=True)
```

Strict executions get the same protection as the built-in `command` type (see [Security](Security)). Whatever the mode, treat `args` as untrusted input.

## Using it from your plugin

Declare CustomsCommands as an optional dependency of your plugin (`soft_depend = ["customscommands"]`) so it is loaded first, and check for `None` as in the example above.

## Legacy discovery (deprecated)

Older integrations used a `CommandManager` class that CustomsCommands found by scanning other plugins' files. That scan is **off by default** (`auto_discover_integrations` in [Configuration](Configuration)) because it is invasive. The files are in the repository's `_for_developers` folder. New integrations should use the methods above.
