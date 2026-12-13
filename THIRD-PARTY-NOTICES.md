# Third-party notices

## MagicPython grammar

`syntaxes/MagicPython.tmLanguage.json` is MagicPython
(https://github.com/MagicStack/MagicPython, commit 7d0f2b22, as shipped in the Visual Studio
Code repository under `extensions/python/syntaxes`). Copyright (c) 2015-present MagicStack Inc.
MIT License, text below.

Modified for Orca, which collapses TextMate scopes into a small set of token kinds. Scope names
are renamed so each construct lands in a kind that themes can color:

- docstrings to comments
- function call names to functions, decorators to annotations
- attributes after a dot to attribute names
- `self` and `cls` to predefined variables
- `None`, `True`, `False`, `NotImplemented` and `...` from `constant.language` to `constant`
- f-string placeholder braces to operators
- number prefixes and suffixes (`0x`, `j`) to numbers, string prefixes (`r`, `f`, `b`) to strings
- raw strings (`r"..."`) from regular expressions to strings
- a backslash at the end of a line inside a string to an escape
- plain names, also in subscripts and f-string placeholders, to variables

Added: a CapWords rule (`MyClass`, `OrderedDict`) that tags those names as types, used as a bare name,
in subscripts and as a call name (`MyClass(...)`, `pd.DataFrame(...)`).

## Language configuration

`syntaxes/language-configuration.json` is based on Visual Studio Code's
`extensions/python/language-configuration.json`. Copyright (c) Microsoft Corporation. MIT License,
same text below.

## MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute,
sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT
OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
