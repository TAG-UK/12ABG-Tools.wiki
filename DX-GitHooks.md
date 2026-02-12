# Local Pre-Commit Hooks

Stop errors and security leaks at the source. This tool installs a "Quality Guard" directly into your local Git repository.

## Installation
```bash
./tools/workspace_manager.py setup-git-hooks
```

## Automated Checks:
Every time you run `git commit`, the hook automatically executes:
1. **Fix Syntax**: Normalizes indentation and formatting.
2. **Security Audit**: Blocks the commit if any tokens or keys are detected.
3. **String Audit**: Warns about localization errors.
