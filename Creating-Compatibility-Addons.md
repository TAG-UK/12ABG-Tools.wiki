# Creating Compatibility Addons (Compats)

Compatibility addons (Compats) are used to "patch" or "extend" existing mods without modifying the original PBO files. This is essential for balancing, fixing bugs, or standardizing external assets for unit-specific use.

## 1. Core Principles

- **Never modify the original mod**: Always create a separate PBO in our `z\uksfta` namespace.
- **Enforce Load Order**: Use `requiredAddons` to ensure the original mod loads *before* your compat.
- **VFS Standard**: Place compats in `z\uksfta\addons\compat` or a project-specific compat folder.

## 2. Setting up the CfgPatches

Your compat MUST list the original mod's `CfgPatches` class in its requirements.

```cpp
class CfgPatches {
    class UKSFTA_Mods_Compat {
        name = "UKSF Taskforce Alpha - Mod Compatibility";
        units[] = {}; // Automate this with our HEMTT Hook
        weapons[] = {};
        requiredAddons[] = {
            "UKSFTA_Mods_Main", // Establish unit categories
            "Original_Mod_PatchClass" // The mod you are patching
        };
    };
};
```

## 3. Patching Strategies

### Strategy A: In-Place Replacement (Overwrite)
Use this when you want to update *every* instance of a vehicle/item in the game (e.g., globally buffing armor).

**Warning:** Do not re-declare base classes like `Turrets` unless you intend to wipe them. Use "Additive Overwrites" where possible.

```cpp
class CfgVehicles {
    class Original_Class_Name {
        armor = 500; // Value is overwritten globally
        class HitPoints {
            class HitEngine { armor = 10; minimalHit = 0.5; };
        };
    };
};
```

### Strategy B: Unique UKSFTA Variants (Inheritance)
Use this when you want to keep the original item but add a "Reinforced" or "Custom" version for unit use.

```cpp
class CfgVehicles {
    class Original_Class_Name; // Forward declaration
    
    class UKSFTA_Reinforced_Variant: Original_Class_Name {
        displayName = "[UKSF] My Reinforced Vehicle";
        scope = 2;
        scopeCurator = 2;
        faction = "UKSFTA_Faction";
        editorCategory = "UKSFTA_Editor_Cat";
        // ... custom stats ...
    };
};
```

## 4. Technical Gotchas

- ***: Ensure your folder contains a `$PBOPREFIX$` file with the correct VFS path.
- **Insignia**: `CfgUnitInsignia` classes do not need to be listed in `units[]` but are often tracked there for mission compatibility.
- **Missing Models**: If you see "No entry...model" errors, it usually means your `requiredAddons` is missing a dependency that the original mod relied on.


## 5. Standardized Damage Model (Campaign Vehicles)

To ensure consistency across the unit's campaign assets, we use a "Realistic Reinforced" model. This ignores high-frequency, low-damage noise while ensuring vehicles are vulnerable to correct calibers.

**Formula:** `Threshold = Vehicle Armor x minimalHit`

| Vehicle Type | Base Armor | minimalHit | Threshold | Real-world Effect |
|--------------|------------|------------|-----------|-------------------|
| **Technical**| 360        | 0.01       | 3.6       | Vulnerable to 5.56mm (hit 8) |
| **Armored SUV**| 550      | 0.01       | 5.5       | Resistant to 5.56mm, vulnerable to 7.62mm (hit 12) |
| **Glass**    | Any        | 0.001      | <1.0      | Breaks with any direct hit |

### Usage in Code:
```cpp
armor = 360; 
class HitPoints {
    class HitEngine { armor = 2; minimalHit = 0.01; }; // Use 0.01 for 5.56 vulnerability
};
```
