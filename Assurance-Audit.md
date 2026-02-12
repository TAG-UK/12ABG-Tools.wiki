# Master Health Audit

The `audit` command is the final gatekeeper for unit quality. It runs the entire assurance suite in a single operation.

## Sequence:
1. **Updates**: Checks for pending mod updates.
2. **Dependencies**: Scans `requiredAddons` for missing links.
3. **Assets**: Detects orphaned binary files (PAA/P3D) to reduce bloat.
4. **Strings**: Validates localization keys vs SQF usage.
5. **Security**: Scans for leaked tokens or private keys.
6. **Signatures**: Verifies PBO signing state.

```bash
./tools/workspace_manager.py audit
```
