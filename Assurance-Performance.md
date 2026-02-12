# Performance Auditing

Texture and asset optimization is critical for a smooth gameplay experience. This tool identifies technical debt before it causes stuttering.

## Checks:
- **Oversized Files**: Alerts if textures exceed 10MB.
- **Naming Conventions**: Ensures files use Arma-standard suffixes (`_co`, `_ca`, `_no`) for correct engine processing.
- **Optimization**: (Future) Check for Power-of-Two dimensions and mipmaps.

```bash
./tools/workspace_manager.py audit-performance
```
