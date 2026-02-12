# Creating Compatibility Addons (Compats)

Compatibility addons are the unit's primary method for balancing, fixing, and standardizing external mods without modifying their original files.

## 1. Directory Structure & VFS

All compats must follow the unit's Virtual File System (VFS) standard.

### Layout:
```text
UKSFTA-Mods/
└── addons/
    └── compat/
        ├── $PBOPREFIX$          <-- Mandatory: "z\uksfta\addons\compat"
        ├── config.cpp           <-- The logic
        └── data/                <-- Textures/UI icons
```

---

## 2. The Configuration Architecture

### A. CfgPatches
Arma loads PBOs based on the `requiredAddons` array.

```cpp
class CfgPatches {
    class UKSFTA_Mods_Compat {
        name = "UKSF Taskforce Alpha - Mod Compatibility";
        units[] = {}; // Automatically filled by our HEMTT Hook
        weapons[] = {};
        requiredAddons[] = {
            "UKSFTA_Mods_Main", // Establish our categories/factions
            "Arlit_Toyota"      // The ORIGINAL mod's patch class
        };
    };
};
```

---

## 3. Writing the Patch Logic

### A. Global Forward Declarations
To overwrite specific values (like `HitEngine`) without breaking the 3D model links, you **must** forward-declare the internal classes at the top of your file.

```cpp
class CfgVehicles {
    class HitPoints;
    class HitBody;
    class HitEngine;
    // ... etc ...
```

### B. Additive Property Patching
Always use inheritance within the `HitPoints` block (`class HitBody: HitBody`) to ensure the vehicle preserves its tires, visual damage, and bullet holes.

---

## 4. Standardized Damage Model (Campaign Vehicles)

For "Reinforced" campaign vehicles, we use a **High Structural, Low Armor** model. This ensures compatibility with **ACE Ballistics** at long range while providing a massive total health pool.

### The Core Math
The engine calculates damage (D) from a hit using this simplified relationship:
$$D = \frac{HitValue^2}{Armor_{Total}} \times (\frac{0.27}{tgtRadius})^2$$

#### 1. The Global Modifiers
- **armor**: The "Thickness" of the shell. Acts as a divisor for incoming damage to specific components.
- **armorStructural**: The "Hull Multiplier". Divides each hit passed to the total structural damage.
  - *Formula:* $Total\_Health \approx armor \times armorStructural$
- **damageResistance**: AI threshold for choosing to engage the vehicle. Unit standard is **0.004**.

#### 2. The Gatekeepers (minimalHit & passThrough)
- **minimalHit**: Threshold for ignoring damage.
  - *Formula:* $Threshold = armor \times minimalHit$
  - Any hit below this value is ignored (ricochet "ping").
- **passThrough**: Percentage of component damage passed to the main hull.
  - `passThrough = 0.1` means only 10% of damage to the Engine affects the vehicle's total "Hull" health.

---

### The Unit Standard
| Vehicle Type | armor | armorStructural | minimalHit | ACE 5.56 Behavior |
|--------------|-------|-----------------|------------|-------------------|
| **Technical**| 150   | 12              | 0.005      | Damaged at all ranges |
| **Armored SUV**| 300 | 15              | 0.01       | Damaged at all ranges |
| **Glass**    | Any   | N/A             | 0.001      | Breaks instantly |

### Why this works:
By keeping `armor` relatively low (150-300), we ensure that 5.56mm rounds have enough "hit" value to penetrate. By setting `armorStructural` very high (12-15), we ensure that even with those penetrations, it takes hundreds of hits to actually destroy the vehicle hull.

---

## 5. Deployment Checklist
1. [ ] `$PBOPREFIX$` matches the folder path.
2. [ ] `requiredAddons` lists the original mod's patch class.
3. [ ] Classes are forward-declared at the global level.
4. [ ] `HitPoints` uses additive inheritance (`class HitBody: HitBody`).
5. [ ] `minimalHit` is set to 0.01 or lower for ACE Ballistics.
6. [ ] Run `hemtt check` to ensure no syntax errors.

## 6. Official References
When patching or extending external assets, ensure compliance with official engine structures:
- [**CfgVehicles Config Reference**](https://community.bistudio.com/wiki/CfgVehicles_Config_Reference): Comprehensive list of vehicle and object properties.
- [**CfgPatches**](https://community.bistudio.com/wiki/CfgPatches): Mandatory registration standard for all addons.
- [**Arma 3: Damage Description**](https://community.bistudio.com/wiki/Arma_3:_Damage_Description): Technical breakdown of the damage engine and hitpoints.
