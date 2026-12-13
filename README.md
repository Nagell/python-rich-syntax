# Python Rich Syntax

Full Python highlighting for Orca. Orca's built-in Python colors know keywords, strings, numbers, comments and a few built-in names, and everything else is just "a name" - `d.wert`, `Depot`, `zufallspfad(...)` and your own variables all look the same. This plugin swaps in the TextMate grammar VS Code uses (MagicPython), adapted to Orca, so each of these gets its own color:

- function definitions and calls, class names and CapWords types
- parameters and keyword arguments
- attributes (`.wert`)
- `self` and `cls`
- built-ins (`print`, `len`, `range`), in the function color: Orca puts them in the same token kind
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

MIT. The grammar is taken from [microsoft/vscode](https://github.com/microsoft/vscode/tree/main/extensions/python/syntaxes) (MIT, originally [MagicPython](https://github.com/MagicStack/MagicPython)); with scope names adapted to Orca; see `THIRD-PARTY-NOTICES.md` for every change.
