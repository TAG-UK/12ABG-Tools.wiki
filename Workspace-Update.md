# Tool Propagation (Update)

The `update` command ensures that all projects in the workspace are using the latest version of the **Platinum DevOps Suite**.

## Usage
```bash
./tools/workspace_manager.py update
```

## What it does:
- Symlinks the `tools/` directory from `UKSFTA-Tools` to the project.
- Physically copies HEMTT hooks and scripts (for CI compatibility).
- Updates GitHub Workflows (`lint.yml`, `build.yml`, etc.).
- Enforces the latest unit `.gitignore` (Diamond Standard).
- Synchronizes the unit's public keys (`.bikey`).
