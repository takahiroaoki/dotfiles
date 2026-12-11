# dotfiles

dotfiles for my own.

This project includes the following procedures.

- Installing GUI tools like `Chrome`, `VSCode`, `Slack`, etc.
- Mac OS Settings
- CLI tool settings like `git`, `mise`, `vscode`, etc.

These settings above are managed through `mise`.

## Prerequisites

- This repository must be cloned as `~/dotfiles` because of `./agent` settings.
- Other repositories must be cloned in `~/workspace` because of `./agent` settings.

## Options

| environment       | packages / tools / settings                                                                                                                         |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Apple Silicon Mac | `chrome`, `docker`, `git`, `go`, `java`, `lima`, `macos`, `macos.*`, `node`, `nordvpn`, `obsidian`, `opencode`, `python`, `rust`, `slack`, `vscode` |
| Ubuntu VM         | `docker`, `git`, `go`, `java`, `lima`, `node`, `opencode`, `python`, `rust`                                                                         |
| GitHub Codespaces | `git`, `go`, `java`, `node`, `opencode`, `python`, `rust`                                                                                           |

## Profiles

Available packaged profiles are listed in `./profiles`.

| profile           | usage                                 |
| ----------------- | ------------------------------------- |
| `mac_personal`    | Apple Silicon Mac for my personal use |
| `mac_work`        | Apple Silicon Mac for my work         |
| `agent_workspace` | Ubuntu VM for agent                   |
| `codespaces`      | GitHub Codespaces                     |

When adding a new profile, make new file, `./profiles/.miserc.${profile}.toml`.

## Setup

1. install git, curl if not installed yet
   ```
   # Mac for example
   $ xcode-select --install
   ```
2. git clone
   ```
   $ cd && git clone https://github.com/takahiroaoki/dotfiles.git
   ```
3. bootstrap
   ```
   $ sh ./dotfiles/scripts/setup ${profile}
   ```
4. set env vars to use AI Agent via WebAPI
   ```
   # Mac for example
   $ echo 'export GEMINI_API_KEY=YOUR_API_KEY' >> ~/.zshrc
   $ echo 'export ANTHROPIC_API_KEY=YOUR_API_KEY' >> ~/.zshrc
   $ echo 'export OPENAI_API_KEY=YOUR_API_KEY' >> ~/.zshrc
   ```
5. `source ~/.zshrc` on Mac or `source ~/.bashrc` on Linux etc.

## Maintenance

### Security

```
# Check known vulnerabilities
$ mise audit

# Upgrade tools with known vulnerabilities
$ mise upgrade --vulnerable
```

### VSCode

```
# After installing new extensions
$ mise run lst_exts

# When updating extensions
$ mise run upd_exts
```

### OpenCode

```
# After update prompts or frontmatters
$ sh ./scripts/sync_opencode
```
