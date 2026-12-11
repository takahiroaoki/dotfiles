# Appendix

## agent_workspace

```
# Create a VM for the first time
$ limactl start ./lima/agent_workspace.yaml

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
