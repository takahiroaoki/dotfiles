# Appendix

## Generals

### Security

```
# Check known vulnerabilities
$ mise audit

# Upgrade tools with known vulnerabilities
$ mise upgrade --vulnerable
```

## Each tools

### VSCode

```
# After installing new extensions
$ mise run lst_exts

# When updating extensions
$ mise run upd_exts
```

### Docker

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
