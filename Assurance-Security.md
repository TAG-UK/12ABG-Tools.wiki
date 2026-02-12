# Security Guard (Guardian)

Proactive security scanning to prevent unit secrets from ever reaching the public.

## Detection Logic:
- **Tokens**: API keys, Discord webhooks, and GitHub tokens.
- **Passwords**: Raw password strings in code or scripts.
- **Private Keys**: Detects `.biprivatekey` files accidentally placed in the wrong folders.

## Enforecement:
The Security Guard is integrated into:
1. The **Master Audit** command.
2. Local **Git Pre-Commit Hooks**.
3. GitHub Actions **CI Pipelines**.
