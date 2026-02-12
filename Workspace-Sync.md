# 🌐 Workspace Synchronization

The **Sync Engine** is the backbone of the unit's distributed development environment. It ensures that every machine in the unit—from developer workstations to the dedicated server—is running identical, bit-perfect versions of all mod dependencies.

---

## 🏗️ How it Works

The system uses a **Lockfile Pattern** similar to modern software development (like NPM or Cargo):

1. **Source of Truth**: `mod_sources.txt` defines which mods the project *needs*.
2. **State Lock**: `mods.lock` records the exact Steam Workshop timestamp of the mod *currently in use*.
3. **Resolution**: The sync tool fetches live data from the Steam API, identifies discrepancies, and uses **SteamCMD** to reconcile the local filesystem.

---

## 🚀 Core Commands

### Full Synchronization
Synchronize submodules and download all Workshop dependencies:
```bash
./tools/workspace_manager.py sync
```

### Offline Synchronization
Sync from the local Steam cache only (skips SteamCMD/Network calls):
```bash
./tools/workspace_manager.py sync --offline
```

---

## 📂 Project Structure
A synchronized project will have the following layout:
```text
UKSFTA-Project/
├── addons/
│   ├── internal_component.pbo
│   └── external_dependency.pbo  <-- Managed by Sync
├── mod_sources.txt              <-- User defined
└── mods.lock                    <-- Auto-generated
```

---

## ⚠️ Important Notes
> [!WARNING]
> **Manual Changes**: Never manually copy PBOs into the `addons/` folder if they are managed by `mod_sources.txt`. They will be purged during the next sync.
>
> **Steam Login**: The first time you run a sync, you may be prompted for your Steam credentials. Use your development account.

---
### 📖 Related Pages
- [Tool Propagation](Workspace-Update)
- [Workshop Intelligence](Workshop-Info)
