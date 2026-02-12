# ⚙️ Environment Setup Guide

Follow these steps to initialize a professional UKSFTA development environment. Our toolkit is designed for Linux environments but supports multiple distributions.

---

## 1. System Dependencies

Select the command corresponding to your operating system to install the core development tools (Python 3, Git, Zip, SteamCMD).

### 🐧 Ubuntu / Debian (Apt)
```bash
sudo apt update && sudo apt install -y python3 python3-pip steamcmd zip git gh
```

### 🏔️ Arch Linux (Pacman)
```bash
sudo pacman -Syu python python-pip steamcmd zip git github-cli
```

### 🎩 Fedora (DNF)
```bash
sudo dnf install python3 python3-pip steamcmd zip git gh
```

### 😈 FreeBSD (Pkg)
```bash
sudo pkg install python3 py311-pip steam-utils zip git gh
```

---

## 2. Python Environment

Our tools utilize the `rich` library for high-fidelity terminal output and `requests` for Workshop interaction.

```bash
pip install --user rich requests pytest
```

---

## 3. Toolchain Verification

Once the system packages are installed, verify your environment using the built-in diagnostic tool:

```bash
./tools/workspace_manager.py check-env
```

The **Platinum DevOps Suite** will verify:
- **HEMTT**: Unit-standard build engine.
- **SteamCMD**: Dependency synchronization.
- **Git GPG**: Cryptographic commit signing.
- **Python Stack**: Management and auditing tools.

---

## 4. Workspace Initialization

1. **Create Workspace**: `mkdir UKSFTA-Dev && cd UKSFTA-Dev`
2. **Clone Tools**: `git clone git@github.com:UKSFTA/UKSFTA-Tools.git`
3. **Bootstrap**: `cd UKSFTA-Tools && ./bootstrap.sh`
4. **Link Projects**: Use the `update` command to propagate tools to your project repositories.

---
### 📖 Related Pages
- [Architecture & Standards](Architecture-and-Standards)
- [Workspace Update](Workspace-Update)
- [Troubleshooting](Troubleshooting)
