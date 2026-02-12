# Release Management

The professional packaging and deployment pipeline for UKSFTA assets.

## The Release Command
```bash
./tools/workspace_manager.py release
```

## Features:
- **Versioning**: Prompts for Patch, Minor, or Major version bumps.
- **Normalization**: Standardizes file timestamps for deterministic builds.
- **GPG Signing**: Formally tags the version in Git with your cryptographic signature.
- **Packaging**: Generates unit-standard ZIP files and consolidates them to the `all_releases` hub.
