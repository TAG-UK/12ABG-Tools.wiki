# 🔍 Master Health Audit

The **Master Audit** is the unit's primary automated gatekeeper. It performs a comprehensive, multi-layered integrity check across all projects in the workspace to ensure they meet the "Diamond Tier" quality standard before release.

---

## 📑 Executive Summary
The `audit` command consolidates six specialized auditing tools into a single sequential operation. It is designed to catch everything from missing dependencies to cryptographic signing errors.

## 🛠️ Technical Sequence

| Order | Phase | Tool | Description |
| :--- | :--- | :--- | :--- |
| **1** | **Updates** | `audit-updates` | Compares local `mods.lock` against live Steam Workshop timestamps. |
| **2** | **Dependencies** | `audit-deps` | Scans `requiredAddons` for missing or circular dependencies. |
| **3** | **Assets** | `audit-assets` | Identifies orphaned `.paa` or `.p3d` files to reduce PBO bloat. |
| **4** | **Strings** | `audit-strings` | Validates stringtable keys against actual usage in SQF/CPP. |
| **5** | **Security** | `audit-security` | Scans for leaked tokens, private keys, or raw passwords. |
| **6** | **Signatures** | `audit-signatures` | Verifies that all built PBOs have valid Unit signatures. |

---

## 🚀 Usage

### Standard Audit
Run the full suite on all projects in the workspace:
```bash
./tools/workspace_manager.py audit
```

### Individual Audit
You can run any phase individually for faster iteration:
```bash
./tools/workspace_manager.py audit-security
```

---

## 💡 Best Practices
> [!TIP]
> **Run Before Committing**: It is recommended to run a full audit before pushing any major changes to ensure the CI/CD pipeline stays green.
>
> **Automated Auditing**: The `audit-security` and `audit-strings` phases are automatically executed by the **Git Pre-Commit Hooks** if installed.

---
### 📖 Related Pages
- [Security Guard](Assurance-Security)
- [Performance Auditing](Assurance-Performance)
- [Signature Verification](Assurance-Signatures)
