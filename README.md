# Claude Code Marketplace maintained by Daniel Volnitsky

## Installation

```bash
# Add the marketplace (once per machine / container)
claude plugin marketplace add https://github.com/DanielVolnitsky/claude-code-marketplace.git

# Install a plugin example
claude plugin install code-review@waytoodanny
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Quality Gates

Every update runs `claude plugin validate .` (schema and layout baseline):

```bash
# macOS / WSL / Git Bash
claude plugin validate .
```

```powershell
# Windows (PowerShell)
claude plugin validate .
```
