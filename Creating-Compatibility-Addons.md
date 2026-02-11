# Creating Compatibility Addons (Compats)

Compatibility addons are the unit's primary method for balancing, fixing, and standardizing external mods without modifying their original files. This ensures our missions remain stable even if the upstream mod updates.

## 1. Directory Structure & VFS

All compats must follow the unit's Virtual File System (VFS) standard. This prevents conflicts with other units and ensures HEMTT can pack the files correctly.

### Layout:
```text
UKSFTA-Mods/
└── addons/
    └── compat/
        ├── $PBOPREFIX$          <-- Mandatory: "z\uksfta\addons\compat"
        ├── config.cpp           <-- The logic
        └── data/                <-- Textures/UI icons
```

### The $PBOPREFIX$ File
This file is a single line of text with **no extension**. It tells Arma where this folder lives in the game's internal memory.
**Content:** `z\uksfta\addons\compat`

---

## 2. The Configuration Architecture

### A. CfgPatches (The Heart of Load Order)
Arma loads PBOs based on the `requiredAddons` array. If you are patching "Mod X", your PBO must wait for "Mod X" to load first.

```cpp
class CfgPatches {
    class UKSFTA_Mods_Compat {
        name = "UKSF Taskforce Alpha - Mod Compatibility";
        units[] = {}; // Automatically filled by our HEMTT Hook
        weapons[] = {};
        requiredAddons[] = {
            "UKSFTA_Mods_Main", // Establish our categories/factions
            "Arlit_Toyota",     // The ORIGINAL mod's patch class
            "Peral_LHA"         // Another dependency
        };
    };
};
```
**Pro Tip:** To find the correct name for `requiredAddons`, open the original mod in the Arma 3 Config Viewer and look at `CfgPatches`. Use the class name, NOT the `.pbo` filename.

---

## 3. Writing the Patch Logic

### A. Forward Declarations
Before you can use or inherit from an external class (like a Toyota or a Ship), you must "declare" it at the top of `CfgVehicles`. This tells the engine: "This class exists elsewhere, don't crash."

```cpp
class CfgVehicles {
    class Peral_LHA; // Forward declaration
    class Arlit_TOYOTA_LC_HZJ79;
```

### B. Patching Strategy: Inheritance (Unique Variants)
This is the **preferred method** for the unit. We create a new, UKSF-specific version of an object. This keeps the original mod's version available for comparison.

```cpp
    class UKSF_Toyota_HZJ79: Arlit_TOYOTA_LC_HZJ79 {
        displayName = "[UKSF] Toyota J79"; // Clear naming convention
        scope = 2;                         // Visible in Editor
        scopeCurator = 2;                  // Visible in Zeus
        faction = "UKSFTA_Faction";        // Defined in main PBO
        editorCategory = "UKSFTA_Editor_Cat";
        editorSubcategory = "UKSFTA_SubCat_Vehicles";
        
        // Custom Stats
        armor = 360;
        armorStructural = 10;
    };
```

### C. Patching Strategy: Overwrite (Global Change)
Use this only if we want to change **every single instance** of a vehicle in the entire game (e.g., fixing a broken script or global armor bug).

```cpp
    class Arlit_TOYOTA_LC_HZJ79 {
        armor = 500; // This changes EVERY Toyota on the map, even enemy ones.
    };
```

---

## 4. Standardized Components

### Damage Multipliers
Always use the **High Structural** model for ACE compatibility:
- **Technicals**: `armor = 200`, `armorStructural = 10`, `minimalHit = 0.005`.
- **Armored SUVs**: `armor = 450`, `armorStructural = 15`, `minimalHit = 0.01`.

### Hidden Selections (Retexturing)
If the original model supports retexturing, you can force our unit skins or clear-out decals:
```cpp
hiddenSelectionsTextures[] = {
    "z\uksfta\addons\compat\data\custom_paint_co.paa",
    "Peral_LHA\data\clear_empty_ca.paa" // Hiding original mod decals
};
```

---

## 5. Deployment Checklist
1. [ ] `$PBOPREFIX$` matches the folder path.
2. [ ] `requiredAddons` lists the original mod's patch class.
3. [ ] Classes are forward-declared.
4. [ ] `displayName` starts with `[UKSF]`.
5. [ ] `faction`, `editorCategory`, and `editorSubcategory` are correctly set.
6. [ ] Run `hemtt check` to ensure no syntax errors.
