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

### The Math:
1. **armor**: The "Thickness". Acts as a divisor for incoming damage. (Lower = More realistic penetration).
2. **armorStructural**: The "Hull Multiplier". (Higher = Harder to explode/kill the vehicle).
3. **minimalHit**: The "Gatekeeper". Bullets with damage below this are ignored. (Always keep low for ACE).

**Formula for Total Health:** `Total_HP ≈ armor * armorStructural`

| Vehicle Type | armor | armorStructural | minimalHit | ACE 5.56 Behavior |
|--------------|-------|-----------------|------------|-------------------|
| **Technical**| 150   | 12              | 0.005      | Damaged at all ranges |
| **Armored SUV**| 300 | 15              | 0.01       | Damaged at all ranges |
| **Glass**    | Any   | N/A             | 0.001      | Breaks instantly |

### Why this works:
By keeping `armor` relatively low (150-300), we ensure that 5.56mm and 7.62mm rounds have enough "hit" value to penetrate and damage the engine/fuel. By setting `armorStructural` very high (12-15), we ensure that even with those penetrations, it takes a huge amount of fire to actually make the vehicle explode.

---

## 5. Deployment Checklist
1. [ ] `$PBOPREFIX$` matches the folder path.
2. [ ] `requiredAddons` lists the original mod's patch class.
3. [ ] Classes are forward-declared at the global level.
4. [ ] `HitPoints` uses additive inheritance (`class HitBody: HitBody`).
5. [ ] `minimalHit` is set to 0.01 or lower for ACE Ballistics.
6. [ ] Run `hemtt check` to ensure no syntax errors.
