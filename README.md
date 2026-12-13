# dotfiles

This project includes the following procedures.

- Installing GUI tools like `Chrome`, `VSCode`, `Slack`, etc.
- Mac OS Settings
- CLI tool settings like `gh`, `lima`, `node`, etc.

These settings above are mainly managed through `mise`.

## Minimum requirements

- git
- curl

Note: This repository must be cloned as `~/dotfiles` because of `./agent` settings if you use agents.

## Options

Available (tested) options in each environment are listed on the following table.

"Option" means packages, tools or settings here.

For details, refer to the files like `mise.${option}.toml`, `mise/${option}.toml`, `${option}/*` and so on.

**Be careful not to use agents like `opencode` or `claudecode` in critical environments because their permissions are optimized to work in isolated environments.**

| options            | Apple Silicon Mac | Ubuntu VM | GitHub Codespaces |
| ------------------ | ----------------- | --------- | ----------------- |
| `chrome`           | ⚪︎                |           |                   |
| `claudecode`       | ⚪︎                | ⚪︎        | ⚪︎                |
| `docker`           | ⚪︎                |           |                   |
| `git`              | ⚪︎                | ⚪︎        | ⚪︎                |
| `github`           | ⚪︎                | ⚪︎        | ⚪︎                |
| `go`               | ⚪︎                | ⚪︎        |                   |
| `infra`            | ⚪︎                | ⚪︎        |                   |
| `java`             | ⚪︎                | ⚪︎        |                   |
| `lima`             | ⚪︎                |           |                   |
| `macos`, `macos.*` | ⚪︎                |           |                   |
| `node`             | ⚪︎                | ⚪︎        |                   |
| `nordvpn`          | ⚪︎                |           |                   |
| `obsidian`         | ⚪︎                |           |                   |
| `opencode`         | ⚪︎                | ⚪︎        | ⚪︎                |
| `python`           | ⚪︎                | ⚪︎        |                   |
| `rust`             | ⚪︎                | ⚪︎        |                   |
| `slack`            | ⚪︎                |           |                   |
| `vscode`           | ⚪︎                |           |                   |

## Profiles

Available packaged profiles are listed in `./profiles`.

| profile                    | usage                                                                               |
| -------------------------- | ----------------------------------------------------------------------------------- |
| `mac_personal`             | Apple Silicon Mac for personal use                                                  |
| `mac_work`                 | Apple Silicon Mac for work                                                          |
| `agent_workspace_personal` | Ubuntu VM for agent for personal use (`docker` is installed in the VM by provision) |
| `agent_workspace_work`     | Ubuntu VM for agent for work (`docker` is installed in the VM by provision)         |
| `codespaces`               | GitHub Codespaces                                                                   |

When adding a new profile, make a new file as `./profiles/.miserc.${profile}.toml`.

## Documents

See the documents in [./docs](./docs).
