# Mission Standardization

Standardizes unit operations to ensure they meet quality, metadata, and architectural standards. UKSFTA missions are managed via HEMTT to provide automated auditing and versioning.

## 1. Mission Management Standards

We follow two distinct paths for managing missions, depending on the distribution goal.

### Path A: The "Mission Pack" (Workshop Distribution)
Use this when building a collection of missions to be released as a mod (appearing in the **Scenarios** menu).

**Structure:**
```text
UKSF-Operation-Pack/
├── addons/
│   └── main/ (Standard mod logic/assets)
└── missions/
    ├── op_daybreak.altis/
    │   ├── mission.sqm
    │   └── description.ext
    └── op_nightfall.tanoa/
        ├── mission.sqm
        └── description.ext
```

**HEMTT Configuration (`project.toml`):**
```toml
[main]
name = "UKSFTA Mission Pack"
prefix = "x\uksfta"
# HEMTT automatically handles folders inside 'missions'
```

---

### Path B: Standalone Mission (Individual Repository)
Use this for one-off operations or training missions where the repository **is** the mission itself.

**Structure:**
```text
UKSF_Op_Daybreak.altis/
├── .hemtt/
├── mission.sqm
├── description.ext
├── init.sqf
└── mod_sources.txt
```

---

## 2. Technical Requirements

### VFS Namespace
- **Addons**: `z\uksfta\addons` (Code and Assets)
- **Missions**: `x\uksfta\missions` (Scenario Data)

### File Naming
Mission PBOs MUST follow the Arma 3 engine naming convention: `name.world.pbo`
- ✅ `uksfta_op_daybreak.altis.pbo`
- ❌ `uksfta_mission_pack.pbo`

---

## 3. Tooling Usage

### Standardization
Bring any existing mission folder up to unit standards:
```bash
./tools/workspace_manager.py mission-setup my_mission.altis
```

### Audit
Verify mission dependencies against the unit's workspace and required mods:
```bash
./tools/workspace_manager.py audit-mission my_mission.altis.pbo
```

---
*Maintained by the UKSFTA Technical Operations Team*

## 4. Official References
For a complete list of supported parameters and advanced configurations, refer to the official Bohemia Interactive documentation:
- [**Description.ext**](https://community.bistudio.com/wiki/Description.ext): Full mission header documentation.
- [**Initialization Order**](https://community.bistudio.com/wiki/Initialization_Order): Detailed breakdown of script execution (Init.sqf, PreInit, PostInit).
- [**CfgFunctions**](https://community.bistudio.com/wiki/CfgFunctions): Standard for registering mission-specific logic.
