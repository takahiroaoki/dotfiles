# DESIGN

## Where are commands supposed to be defined?

| place                                     | usage                                                                             |
| ----------------------------------------- | --------------------------------------------------------------------------------- |
| `mise.*.toml`                             | Those are executed only on this project.                                          |
| `mise/*.toml`                             | Those are executed everywhere, and depend on their CWDs.                          |
| `~/.zshrc`, `~/.bashrc` via `mise.*.toml` | Those are executed everywhere, and **DO NOT** depend on their CWDs.               |
| `scripts/*`                               | Those are executed before `mise bootstrap`. They can also have other entrypoints. |

## Shell functions or aliases?

Define basically shell functions in `~/.zshrc` and so on, rather than aliases.

Functions offer more predictable execution (avoiding text-expansion pitfalls), easier future extensibility, and negligible performance overhead compared to aliases.
