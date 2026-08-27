The Application Uninstaller removes applications along with their related files: caches, preferences, application support data, logs, and saved states.

## How It Works

The uninstaller matches an app against the built-in app registry (251 apps + 66 toolchains) and scans the filesystem for residual files using 30 evidence types, including the application's own metadata and well-known path patterns.

## Tabs

### Applications

The main tab lists installed apps. Select one or drag an `.app` bundle onto the drop zone to analyze.

### Leftovers

A dedicated tab for orphaned residuals — remnants left behind by apps that were already deleted. Scan, filter by confidence tier, and clean.

## Orphan Detection

The orphan scanner finds remnants of apps that are no longer installed. Each orphan is scored using evidence-based analysis (bundle ID, plist presence, container paths, file patterns) and assigned a confidence tier:

| Tier | Meaning |
|---|---|
| Very Likely | Strong evidence; safe to remove |
| Likely | Good evidence; review recommended |
| Possible | Weak evidence; manual review recommended |
| Unlikely | Minimal evidence; skip by default |

Only items scoring **Very Likely** or above are included in the scan results.

## Post-Uninstall Leftovers

After an app is uninstalled, if leftover files remain, a sheet appears listing them with per-item evidence and confidence. You can clean them immediately or dismiss for later.

## App Assistant

Some apps bundle helper tools (e.g., `macOS_Assistant`, `macOSHelper`). When detected, the uninstaller asks whether the helper should be removed together with the app and collapses the choice into a single dialog.

## Difficulty Rating

Each uninstall is rated by how thoroughly the app can be removed:

| Level | Meaning |
|---|---|
| Critical | App has known difficult-to-remove components; manual review recommended |
| High | Significant residual risk |
| Medium | Standard removal |
| Low | Clean removal expected |

The rating is stored in the app metadata and is shown alongside the uninstall button.

## Confidence Tiers

Related files are grouped into tiers based on match strength:

- **Excellent** — direct matches from the registry
- **Good** — filename-based matches
- **Unknown** — location-based matches (user confirms)

## Scan Modes

| Mode | Behavior |
|---|---|
| Safe | Uses cached results when available; faster |
| Balanced | Always re-scans for current state |

## Drag & Drop

Drag an `.app` bundle (even one not in the registry) onto the drop zone. The uninstaller analyzes it and resolves all related paths.

## Uninstall Steps

1. Confirmation dialog shows what will be removed
2. Apps are closed before uninstallation
3. Registry files are removed by category, with per-file error reporting
4. The user is prompted for the administrator password if elevated paths are involved
5. If leftovers remain after uninstall, the post-uninstall leftovers sheet appears
6. Remaining items are reported in the summary if any were skipped
