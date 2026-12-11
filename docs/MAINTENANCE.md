# Maintenance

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

### OpenCode

```
# After update prompts or frontmatters
$ sh ./scripts/sync_opencode
```
