# Mission Standardization

Standardizes any mission folder (new or existing) to ensure it meets unit quality and metadata standards.

## Usage:
```bash
./tools/workspace_manager.py mission-setup my_mission.altis [--framework]
```

## What it does:
- **description.ext**: Generates/Updates headers with unit branding and performance settings.
- **init.sqf**: Creates standard initialization blocks.
- **HEMTT**: Injects project configuration so the mission can be built/audited like a mod.
- **Framework**: (Optional) Injects the unit's tactical mission framework.
