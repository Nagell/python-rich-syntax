# Python Rich Syntax

Full Python highlighting for Orca. Orca's built-in Python colors know keywords, strings, numbers and comments, and everything else is just "a name" - `d.wert`, `range(...)`, `self` and your own functions all look the same. This plugin swaps in the TextMate grammar VS Code uses (MagicPython), so each of these gets its own scope:

- function definitions and calls
- parameters and keyword arguments
- attributes (`.wert`)
- `self` and `cls`
- built-ins (`print`, `len`, `range`)
- decorators, f-string placeholders, docstrings, `CONSTANTS`

How it looks depends on your theme. Themes that only style the basics show little difference, while [Dimmed Graphite](https://github.com/Nagell/dimmed-graphite) styles all of the above.

Highlighting only: go to definition, hover info and completions for Python need a language server, which Orca doesn't support yet ([#14872](https://github.com/stablyai/orca/issues/14872)).

## Install

Find **Python Rich Syntax** under Settings → Plugins, or:

```sh
orca plugin install https://github.com/Nagell/python-rich-syntax.git
```

Covers `.py`, `.pyi` and `.pyw`. Disable the plugin to get Orca's own Python colors back.

## License

MIT. The grammar is taken from [microsoft/vscode](https://github.com/microsoft/vscode/tree/main/extensions/python/syntaxes) (MIT, originally [MagicPython](https://github.com/MagicStack/MagicPython)); with a few scope names renamed for Orca; see `THIRD-PARTY-NOTICES.md`.
