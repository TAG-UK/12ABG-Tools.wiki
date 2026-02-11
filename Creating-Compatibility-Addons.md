# Creating Compatibility Addons (Compats)

Compatibility addons (Compats) are used to "patch" or "extend" existing mods without modifying the original PBO files.

## Standardized Damage Model (Campaign Vehicles)

For "Reinforced" campaign vehicles, we use a **High Structural** model. This ensures compatibility with **ACE Ballistics** at long range while tripling the vehicle's effective health pool.

### The Strategy:
- **armorStructural**: High values (10-15) to triple the total health.
- **minimalHit**: Low values (0.005 - 0.01) to ensure bullets always cause some damage, preventing "Invincibility" bugs at distance.

| Vehicle Type | armor | armorStructural | minimalHit | Threshold | ACE 5.56 Behavior |
|--------------|-------|-----------------|------------|-----------|-------------------|
| **Technical**| 200   | 10              | 0.005      | 1.0       | Damaged at all ranges |
| **Armored SUV**| 450 | 15              | 0.01       | 4.5       | Damaged at all ranges |
| **Glass**    | Any   | N/A             | 0.001      | <0.5      | Breaks instantly |

