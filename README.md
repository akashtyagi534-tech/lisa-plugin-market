# Lisa Plugins Marketplace

Open-source **plugins** for [Lisa](https://github.com/akashtyagi534-tech/lisa-plugin-market) — the voice-first Windows AI assistant.

A plugin gives Lisa a **new tool** she can call by voice. It's just one Python `.py` file.
Anyone can contribute: write a file, open a pull request, and it shows up in every Lisa's
**PLUGINS → Marketplace** tab for one-click install.

> No account, no build step, no framework. If you can write a Python function, you can write a Lisa plugin.

---

## Install a plugin (as a user)

Inside Lisa:

1. Open the **PLUGINS** tab.
2. Expand **🛒 Marketplace** and hit **Install** on any plugin — **or** paste a link to a
   `.py` file under **Install from URL**.
3. Restart Lisa. The plugin's tools are now live — just ask for them by voice.

You can also download any `plugins/*.py` file from this repo and add it with
**PLUGINS → Add plugin file**.

---

## The plugin format

A plugin is a single `.py` file that defines normal functions plus one module-level
`LISA_PLUGIN` dict:

```python
def say_hello(name: str) -> str:
    """Return value is spoken back to the user."""
    return f"Hello {name}, Lisa here!"

LISA_PLUGIN = {
    "name": "hello_plugin",
    "description": "A tiny demo plugin that greets people.",
    "tools": [
        {
            "name": "say_hello",                 # must match the function name
            "description": "Greet a person by name.",
            "parameters": {                       # JSON schema; OMIT if the tool takes no args
                "type": "object",
                "properties": {
                    "name": {"type": "string", "description": "The person's name"}
                },
                "required": ["name"]
            },
            "function": say_hello,                 # the function object itself
        }
    ],
}
```

**Rules**

- Each tool function takes simple args (`str`/`int`/`float`/`bool`) and **returns a short string**
  (that string is what Lisa says).
- Allowed JSON parameter types: `string`, `integer`, `number`, `boolean`, `array`, `object`.
- Omit the `parameters` key entirely for a no-argument tool.
- No `async`. No Lisa-specific imports. No code that runs on import except defining
  functions and `LISA_PLUGIN`.
- Prefer the Python standard library. If you need a third-party package, say so in your PR —
  the user must have it installed.

See the [`plugins/`](plugins) folder for six working examples.

---

## Contribute a plugin

1. Fork this repo.
2. Add your file to [`plugins/`](plugins), e.g. `plugins/my_tool.py`.
3. Add an entry to [`index.json`](index.json):

   ```json
   {
     "name": "my_tool",
     "description": "One line about what it does.",
     "author": "your-github-handle",
     "path": "plugins/my_tool.py",
     "tools": ["my_tool_function"]
   }
   ```

4. Open a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for the checklist.

---

## Want a custom plugin built for you?

Complex integration (a private API, an app, an automation)? Get one built and delivered
ready-to-add: **https://github.com/akashtyagi534-tech/lisa-plugin-market/issues**

---

## License

[MIT](LICENSE) — free to use, modify and share. Each contributed plugin is licensed the same
unless its file header says otherwise.

---

## Integrity files

- `catalog.json` — catalog consumed by the LisaAI marketplace. Each entry's `sha256`
  is the SHA-256 of the integrity payload (`id`, `name`, `version`, `category`,
  `summary`, `skillIds` joined with newlines); `verified` is derived from that digest.
- `index.json` — tooling index with plugin metadata, payload digest, per-plugin file
  SHA-256 and `fileHashes` for repository content files.

Raw catalog URL:
`https://raw.githubusercontent.com/akashtyagi534-tech/lisa-plugin-market/main/catalog.json`
