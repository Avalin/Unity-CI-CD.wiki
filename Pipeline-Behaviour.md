
### 🧹 Build Environment Optimization
The pipeline can prepare GitHub runners before Unity builds to ensure sufficient disk space and improve build reliability.
This is currently only adjustable within the config file found in `.github/config/defaults.json`.

Example:
```json
"build": {
  "checkFreeDiskSpace": "custom",
  "checkFreeDiskSpaceCustomTargets": ["Android"]
}
```

| Value         | Behaviour|
|---------------------|---------------------------------------------------------------|
| `always`     | The build step will always check for free disk space before building |
| `custom`       | The build step will only check for free disk space on targets listed in _checkFreeDiskSpaceCustomTargets_ |
| `never`      | The build step will never check for free disk space before building  |

Per default, checkFreeDiskSpace is set to _always_.