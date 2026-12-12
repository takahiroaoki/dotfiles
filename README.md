# dotfiles

dotfiles for my own.

This project includes the following procedures.

- Installing GUI tools like `Chrome`, `VSCode`, `Slack`, etc.
- Mac OS Settings
- CLI tool settings like `git`, `mise`, `vscode`, etc.

These settings above are mainly managed through `mise`.

## Minimum requirements

- git
- curl

Note: This repository must be cloned as `~/dotfiles` because of `./agent` settings if you use agents.

## Options

| environment       | packages / tools / settings                                                                                                                                       |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Apple Silicon Mac | `chrome`, `claudecode`, `docker`, `git`, `go`, `java`, `lima`, `macos`, `macos.*`, `node`, `nordvpn`, `obsidian`, `opencode`, `python`, `rust`, `slack`, `vscode` |
| Ubuntu VM         | `claudecode`, `git`, `go`, `java`, `lima`, `node`, `opencode`, `python`, `rust`                                                                                   |
| GitHub Codespaces | `git`, `go`, `java`, `node`, `opencode`, `python`, `rust`                                                                                                         |

**Be careful not to use agents like `opencode` or `claudecode` in critical environments because they are optimized to work in isolated environments.**

## Profiles

Available packaged profiles are listed in `./profiles`.

| profile                    | usage                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------- |
| `mac_personal`             | Apple Silicon Mac for my personal use                                                  |
| `mac_work`                 | Apple Silicon Mac for my work                                                          |
| `agent_workspace_personal` | Ubuntu VM for agent for my personal use (`docker` is installed in the VM by provision) |
| `agent_workspace_work`     | Ubuntu VM for agent for my work (`docker` is installed in the VM by provision)         |
| `codespaces`               | GitHub Codespaces                                                                      |

When adding a new profile, make new file, `./profiles/.miserc.${profile}.toml`.

## Documents

See the documents in [./docs](./docs).
