<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![MIT License][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h3 align="center">Python Rich Syntax</h3>

  <p align="center">
    Full Python highlighting for Orca
    <br />
    <br />
    <a href="https://github.com/Nagell/python-rich-syntax/issues/new?labels=bug">Report Bug</a>
    ·
    <a href="https://github.com/Nagell/python-rich-syntax/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#what-gets-colored">What Gets Colored</a></li>
        <li><a href="#limitations">Limitations</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

![Cover](images/cover.jpg)

Orca's built-in Python highlighting knows keywords, strings, numbers, comments and a handful of built-in names. Everything else is just "a name": a function call, a class, an attribute and a local variable all look the same, which makes larger files surprisingly hard to scan.

This plugin replaces it with MagicPython, the TextMate grammar VS Code uses for Python, adapted to Orca. Orca collapses TextMate scopes into a small set of token kinds, so the grammar's scopes are renamed to land in kinds a theme can color, and one rule is added for class names.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### What Gets Colored

- function definitions and calls
- class names and CapWords types, also in type hints and subscripts (`list[MyType]`)
- parameters and keyword arguments
- attributes after a dot (`obj.attr`)
- `self` and `cls`
- `None`, `True`, `False` and `CONSTANTS`
- decorators, f-string placeholders and docstrings (colored like comments)

How it looks depends on your theme: themes that only style the basics show little difference, while [Dimmed Graphite](https://github.com/Nagell/dimmed-graphite) styles all of the above.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Limitations

- **Highlighting only.** Go to definition, hover info and completions need a language server, which Orca doesn't support yet ([stablyai/orca#14872](https://github.com/stablyai/orca/issues/14872)).
- **Built-ins share the function color.** `print` and your own functions land in the same Orca token kind.
- **Class names are detected by convention**, not by type information: any CapWords name counts as a type.
- **`None` in a type hint** looks like `None` as a value; the grammar can't tell them apart.
- **Brackets inside strings and docstrings** still get bracket-pair colors; Orca doesn't let a plugin grammar opt out.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

- [MagicPython](https://github.com/MagicStack/MagicPython), as shipped in [VS Code](https://github.com/microsoft/vscode/tree/main/extensions/python/syntaxes)
- [Orca plugin API](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-syntax.md) (syntax plugin)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

- [Orca](https://github.com/stablyai/orca) 1.4.246 or newer

### Installation

1. Find **Python Rich Syntax** under Settings → Plugins, or install it from the repository:

   ```sh
   orca plugin install https://github.com/Nagell/python-rich-syntax.git
   ```

   On Windows with WSL, run it with the Windows `orca.exe`; Orca's CLI inside WSL can't install plugins.

2. Open any `.py`, `.pyi` or `.pyw` file. To get Orca's own Python colors back, disable the plugin.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information. The grammar is MagicPython (MIT, MagicStack Inc.) with scope names adapted to Orca, and the language configuration is based on VS Code's (MIT, Microsoft); `THIRD-PARTY-NOTICES.md` lists every change.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Dawid Nitka - [LinkedIn][linkedin-url]

Project Link: [https://github.com/Nagell/python-rich-syntax](https://github.com/Nagell/python-rich-syntax)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

- [MagicPython](https://github.com/MagicStack/MagicPython)
- [Visual Studio Code](https://github.com/microsoft/vscode)
- [Orca](https://github.com/stablyai/orca)
- [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[license-shield]: https://img.shields.io/badge/License-MIT-lightgrey.svg?style=for-the-badge
[license-url]: ./LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/dawidnitka
