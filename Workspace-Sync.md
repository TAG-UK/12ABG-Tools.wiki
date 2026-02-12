# Workspace Sync & Dependency Management

The `sync` command is the heart of the unit's dependency management system. It ensures that every developer is working with the exact same versions of external mods.

## Core Commands
- **`./tools/workspace_manager.py sync`**: Pulls all Workshop dependencies defined in `mod_sources.txt` and updates `mods.lock`.
- **`--offline`**: Skips SteamCMD downloads and synchronizes from the local Steam cache only.

## How it Works
1. Scans `mod_sources.txt` for Workshop IDs.
2. Resolves deep dependencies (e.g., if you add a mod that requires CBA, CBA is added automatically).
3. Compares live Steam timestamps with `mods.lock`.
4. Downloads missing/outdated PBOs via SteamCMD.
5. Populates the `addons/` directory with the required files.
