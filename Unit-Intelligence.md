# Intelligence Dashboards

The Unit Intelligence suite provides a high-level overview of the entire unit's technical state.

## Dashboard
```bash
./tools/workspace_manager.py dashboard
```
Shows every project, its current version, number of components, and whether it is synchronized with the latest mods.

## GitHub Pipeline Matrix
```bash
./tools/workspace_manager.py gh-runs
```
Monitors the real-time status of all unit CI/CD runners across every repository. Displays Success (✅), Failure (❌), or Running (⏳) states.
