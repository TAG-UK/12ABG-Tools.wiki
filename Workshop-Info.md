# Workshop Auditing

Direct integration with the Steam Workshop API to monitor unit assets and dependency health.

## Workshop Info
```bash
./tools/workspace_manager.py workshop-info
```
Queries the live Steam API for all unit projects. Displays:
- **Visibility**: Public, Unlisted, or Private.
- **Size**: Current published file size.
- **Timestamps**: Exactly when the mod was posted and last updated.

## Modlist Size
```bash
./tools/workspace_manager.py modlist-size [file]
```
Calculates the total download size of any Arma 3 modlist (HTML or text). Useful for planning repo sizes or player requirements.
