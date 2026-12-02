The Application Uninstaller removes applications along with their related files: caches, preferences, application support data, logs, and saved states.

## How It Works

The uninstaller matches an app against the built-in app catalog (2,422 cataloged remnant paths) and scans the filesystem for residual files using 30 evidence types, including Bundle ID, Team ID, Spotlight metadata, and Launch Services records. Candidate matching uses word-boundary rules to prevent false positives.

To keep scanning fast and memory-bounded across large app libraries:

- **Single-pass indexing** — `ResidualScanIndex` takes a single bulk `URLResourceValues` snapshot of standard `~/Library`, `/Library`, Darwin (`DarwinUserDirectories` current-user `…/C` and `…/X`), receipt, Homebrew, and `/tmp` roots with inverted token lookup and a single `pkgutil --pkgs` pass; `SafetyManager` keeps root `…/C`/`…/X` and `com.apple.*` entries protected
- **Bounded caching & icons** — `AppIconCache` renders icons off the main thread at 64/128px (`RenderGate` max 4 concurrent), alongside bounded `PlistContentCache` (512 entries), size caches (4,096 entries), and coalesced `lsregister -dump` parsing
- **In-process checks & POSIX sizing** — code signatures are verified in-process via `SecStaticCode`, and directory sizes are computed iteratively with POSIX `fstatat` (skipping `SF_DATALESS` iCloud items and protecting against inode cycles)
- **Policy-bounded concurrency & Spotlight-off resilience** — background deep scans run via `BoundedConcurrency.map` using the active `ScanResourcePolicy` concurrency limit while preserving user checkbox selections; `SpotlightMetadata` guards `MDItemCreate` against `nil` when indexing is disabled (`mdutil -a -i off`), skips `mdfind` lookups, falls back to `contentAccessDate`, and displays a Spotlight status banner

## Uninstallation Pipeline

Removal runs in three stages:

1. **Soft quit** — running instances are asked to quit gracefully (3-second deadline), then force-terminated if still running
2. **`launchd` bootout** — bundled helper services are unloaded from `launchd`
3. **File trashing** — app bundle and related files are moved to Trash; administrator password is requested if elevated paths are involved

When enabled in Settings → Cleanup, the uninstaller also removes the app's Dock icon (`com.apple.dock`) with multi-version protection so other installed versions of the same app keep their Dock tiles.

Apps that contain only Intel binaries (`executableArchitectures`) are marked with an **Intel-only** badge. Application cards also show inline TCC privacy permission chips that link directly to [[Privacy Inspector]]. If system daemons, `.kext`/`.systemextension` bundles, privileged helpers, or hardware plug-ins are removed, a restart recommendation banner offers the standard macOS `loginwindow` restart dialog.

## Browser & Data Protection

Exact bundle ID matching (`DeletionPolicy`, `browserSpecs`) ensures Chrome/Chromium extensions, Local Storage, IndexedDB, Cookies, and Login Data stay intact during cleanup, PWA uninstall, and browser uninstalls unless explicitly selected (`VerificationEngine` respects unchecked profiles).

## Tabs

### Applications

The main tab lists installed apps from `/Applications`, `~/Applications`, and writable `<ExternalVolume>/Applications` (including symlinked `.app` bundles). Select one or drag an `.app` bundle onto the drop zone to analyze.

### Leftovers

A dedicated tab for orphaned residuals — remnants left behind by apps that were already deleted. LaunchAgents and LaunchDaemons are grouped under **Launch Agents**, and versioned plist names (such as `python3.8.plist`) are preserved intact. Scan, filter by confidence tier, and clean.

## Orphan Detection

The orphan scanner finds remnants of apps that are no longer installed. Each orphan is scored using evidence-based analysis (bundle ID, plist presence, container paths, file patterns) and assigned a confidence tier:

| Tier | Meaning |
|---|---|
| Guaranteed | Direct evidence; safe to remove |
| Very Likely | Strong evidence; included in results (minimum threshold) |
| Possible | Weak evidence; not included in standalone results |
| Ignore | Not a candidate |

Only items scoring **Very Likely** or above are included in the scan results. `OrphanScanner` checks Homebrew Cellar/`opt` and `Program`/`ProgramArguments` executables so active `homebrew.mxcl.*`, `homebrew.cask.*`, MacPorts, and Nix services are not flagged as leftovers. Shared system containers (`tvappservices.*`) and shared crash/telemetry/updater SDKs (`io.sentry`, `com.plausiblelabs.crashreporter`, `com.google.keystone`, `com.crashlytics.*`) are also guarded against false positives. Cleanup falls back to privilege escalation when system-owned leftovers require it.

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

Related files are grouped into four tiers:

- **Guaranteed** — direct matches from the catalog (Bundle ID, receipts)
- **Very Likely** — strong filename or metadata matches
- **Possible** — location-based matches (user confirms)
- **Ignore** — excluded from selection

## Scan Modes

| Mode | Behavior |
|---|---|
| Safe | High-confidence matches only (Bundle ID, app name, package receipts); no Spotlight. Minimal risk of removing shared files |
| Balanced (default) | Full scan including Spotlight (`mdfind`), extended paths, and all possible matches. Finds residuals in non-standard locations |

## Drag & Drop

Drag an `.app` bundle (even one not in the catalog) onto the drop zone. The uninstaller analyzes it and resolves all related paths.

## Uninstall Steps

1. Confirmation dialog shows what will be removed
2. The three-stage pipeline runs (soft quit → `launchd` bootout → trashing)
3. Files are removed by category, with per-file error reporting (including `failedDeletions` if an external volume is read-only or ejected)
4. If leftovers remain after uninstall, the post-uninstall leftovers sheet appears
5. If system daemons, `.kext`/`.systemextension` bundles, privileged helpers, or hardware plug-ins were removed, a restart recommendation banner appears
6. Remaining items are reported in the summary if any were skipped
