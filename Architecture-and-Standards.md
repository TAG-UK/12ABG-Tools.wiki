# TAG UK Architecture & Standards

## 1. The Real Virtuality Engine VFS
The Arma 3 engine (Real Virtuality) utilizes a **Virtual File System (VFS)**. To prevent "Corrupt Mod" errors and performance bottlenecks, TAG UK mods strictly adhere to these VFS standards:

### **Prefix Mapping ($PBOPREFIX$)**
Every PBO must contain a `$PBOPREFIX$` file in its root. This defines the virtual path (e.g., `z\tag\addons\main`). 
- **Requirement:** All internal references (includes, paths) must use the absolute virtual path. 
- **Validation:** Running `hemtt script check_prefixes` verifies this across the workspace.

## 2. Logic vs. Assets Split
To minimize update sizes and validation errors, we decouple code from binary assets.

### **The Brain: 12ABG-Scripts**
- **Purpose:** Centralized logic core.
- **Registration:** Uses `CfgFunctions` for engine-native autoloading.
- **Macros:** Integrates with the **CBA Framework** via `script_macros.hpp`. This allows using `GVAR(variable)` which resolves to `TAG_scripts_main_variable`.

### **The Body: 12ABG-Mods & Maps**
- **Purpose:** 3D Models, Textures, and Terrains.
- **Interaction:** These projects should contain zero raw `.sqf` files. They "call" the Brain via functions.

## 3. Metadata Integrity
The Arma 3 Launcher is highly sensitive to `meta.cpp` inconsistencies.

- **Timestamp Standard:** We use the 64-bit Win32 FileTime epoch (100-nanosecond intervals since Jan 1, 1601).
- **PublishedID Enforcement:** The `publishedid` in `meta.cpp` must match the Steam Workshop ID exactly. Our `build.sh` enforces this automatically.

## Official References
Our internal standards follow the core architecture of the Realvirtuality 4 engine:
- [**The Virtual File System (VFS)**](https://community.bistudio.com/wiki/The_Virtual_File_System): The foundation of our `z\tag` and `x\tag` namespaces.
- [**Arma 3: Modding - Basic Configs**](https://community.bistudio.com/wiki/Arma_3:_Modding_-_Basic_Configs): Industry standard for component registration.
