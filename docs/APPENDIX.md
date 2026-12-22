# Appendix

## Generals

### Security

```
# Check known vulnerabilities
$ mise audit

# Upgrade tools with known vulnerabilities
$ mise upgrade --vulnerable

# Remove unused tools and settings
$ mise prune --dry-run
$ mise prune
```

## Each tools

### GitHub

Use [Fine-grained PAT](https://github.com/settings/personal-access-tokens) in `agent_workspace_*`.

```
# Login with your PAT
$ gh auth login --with-token "github_pat_xxxxxxxxxxxx"

# Use gh for git commands
$ gh auth setup-git

# Check the status
$ gh auth status

# Set your agent as an author
$ git config --global user.name "xxxxx"
$ git config --global user.email "xxxxx@users.noreply.github.com"
```

### VSCode

```
# After installing new extensions
$ mise run lst_exts

# When updating extensions
$ mise run upd_exts
```

### Docker

For now, the `docker` option needs the `lima` option to be enabled.

Before using docker commands, you have to start VM for the docker environment.

```
# Start a VM
$ colima start

# Edit the VM specs.
$ colima template

# Stop the VM
$ colima stop
```

### Lima

```
# Create a VM for the first time
$ limactl start ./lima/agent_workspace.yaml --param profile=personal
$ limactl start ./lima/agent_workspace.yaml --param profile=work

# Start the existing VM
$ limactl start agent_workspace

# List VMs
$ limactl list

# Stop the VM
$ limactl stop agent_workspace

# This also stops the VM
$ stop_agent_workspace

# Delete the VM
$ limactl delete agent_workspace

# SSH to the VM
$ limactl shell agent_workspace

$ SSH to the VM with some environment variables.
$ ssh_agent_workspace
```

You can also ssh to the VM by `Remote - SSH`, a VSCode extension.

### Agents (OpenCode / Claude Code)

```
# After update prompts or frontmatters
$ sh ./scripts/build_agents
```

### Node

When enabling `node`, this command can be used.

```
# Same as `npx prettier --write .`
$ mise run prettier
```
