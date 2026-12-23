The Application Uninstaller removes applications along with their related files: caches, preferences, application support data, logs, and saved states.

## How It Works

The uninstaller matches an app against the built-in app catalog (2,640 cataloged remnant paths) and scans the filesystem for residual files using 30 evidence types, including Bundle ID, Team ID, Spotlight metadata, Launch Services records, embedded nested bundle IDs, and local Homebrew Cask metadata. Candidate matching uses word-boundary and kebab/snake/compact name normalization rules to prevent false positives.

To keep scanning fast and memory-bounded across large app libraries:

- **Single-pass indexing & deeper coverage** — `ResidualScanIndex` takes a single bulk `URLResourceValues` snapshot of standard `~/Library` (`Containers`, `Group Containers`, `HTTPStorages`, `WebKit`, `Application Scripts`, `Logs`), `/Library`, Darwin (`DarwinUserDirectories` current-user `…/C` and `…/X`), nested `~/.config` / `~/.cache` / `~/.local/share`, receipt, Homebrew, and `/tmp` roots with inverted token lookup and a single `pkgutil --pkgs` pass; `SafetyManager` keeps root `…/C`/`…/X` and `com.apple.*` entries protected, and `UserScanExclusions` skips user-excluded paths
- **Nested bundles, `launchd` & Homebrew Cask** — `NestedBundleIdentifiers` inspects `.appex`, `.xpc`, LoginItems, system extensions, and `SMPrivilegedExecutables`; links `LaunchAgents`/`LaunchDaemons` by `Program`/`ProgramArguments`; `HomebrewCaskCatalog` reads local `cask.jws.json` (`zap.trash`, offline only) and matching Caskroom folders
- **Bounded caching & icons** — `AppIconCache` renders icons off the main thread at 64/128px (`RenderGate` max 4 concurrent), alongside bounded `PlistContentCache` (512 entries), size caches (4,096 entries), and coalesced `lsregister -dump` parsing
- **In-process checks & POSIX sizing** — code signatures are verified in-process via `SecStaticCode`, and directory sizes are computed iteratively with POSIX `fstatat` (skipping `SF_DATALESS` iCloud items and protecting against inode cycles)
- **Policy-bounded concurrency & Spotlight-off resilience** — background deep scans run via `BoundedConcurrency.map` using the active `ScanResourcePolicy` concurrency limit while preserving user checkbox selections; `SpotlightMetadata` guards `MDItemCreate` against `nil` when indexing is disabled (`mdutil -a -i off`), skips `mdfind` lookups, falls back to `contentAccessDate`, and displays a Spotlight status banner

## Uninstallation Pipeline

Removal runs in three bundle-first stages:

1. **Soft quit** — `AppQuitter` asks running instances to quit gracefully (10-second timeout) and never force-terminates. If the app stays open (for example due to an unsaved document), the uninstall stops and nothing is deleted
2. **`launchd` bootout** — bundled helper services are unloaded from `launchd`
3. **Bundle-first file removal** — the `.app` bundle is removed first. If the `.app` cannot be removed, its related files, Dock icon, and installer receipt stay untouched. Root-owned `.pkg` and Mac App Store bundles, system `LaunchDaemons`, and `pkgutil --forget` are batched into a single administrator password prompt. Detailed `TrashError` alerts explain what blocked removal and link directly to **App Management** or **Full Disk Access** settings when missing. One protected leftover is skipped with a clear reason instead of aborting the whole uninstall, and multi-version apps continue if one version fails (keeping shared data for remaining versions)

When enabled in Settings → Cleanup, the uninstaller also removes the app's Dock icon (`com.apple.dock`) with multi-version protection so other installed versions of the same app keep their Dock tiles.

Apps that contain only Intel binaries (`executableArchitectures`) are marked with an **Intel-only** badge. Application cards also show inline TCC privacy permission chips that link directly to [[Privacy Inspector]]. If system daemons, `.kext`/`.systemextension` bundles, privileged helpers, or hardware plug-ins are removed, a restart recommendation banner offers the standard macOS `loginwindow` restart dialog.

## Browser & Data Protection

Exact bundle ID matching (`DeletionPolicy`, `browserSpecs`) ensures Chrome/Chromium extensions, Local Storage, IndexedDB, Cookies, and Login Data stay intact during cleanup, PWA uninstall, and browser uninstalls unless explicitly selected (`VerificationEngine` respects unchecked profiles).

## Tabs

### Applications

The main tab lists installed apps from `/Applications`, `~/Applications`, and writable `<ExternalVolume>/Applications` (including symlinked `.app` bundles). Select one or drag an `.app` bundle onto the drop zone to analyze. The toolbar includes a `Safe` / `Balanced` mode pill linking to Settings, a hover-styled **Explain** AI button, compact TCC chips, sticky bottom bars, sorting (size, oldest last-used date, or name), and filters (**All**, **Unused** 3/6/12 months, **Intel / Rosetta**) with counts and sizes (empty filter chips stay hidden).

**Reset App Data** removes an app's selected caches, preferences, and containers while keeping the `.app`, Dock icon, and installer receipt intact. It uses its own confirmation dialog, a browser-data warning when applicable, and logs a history entry.

### Leftovers

A dedicated tab for orphaned residuals — remnants left behind by apps that were already deleted. Opens to an idle screen with a confidence-level legend. Results are grouped by app (`OrphanGroup`) with total size, tri-state checkboxes, and **Confidence** / **Size** sorting. LaunchAgents and LaunchDaemons are grouped under **Launch Agents**, and versioned plist names (such as `python3.8.plist`) are preserved intact.

## Orphan Detection

The orphan scanner matches ownership against the specific installed app rather than broad vendor prefixes or generic words. It detects named app folders, extended reverse-DNS prefixes, `ByHost` UUID plists, `.sfl*` / `.binarycookies` files, and `LaunchAgents` whose target executable is gone. Vendor hubs (`Google`, `JetBrains`, `Microsoft`, `Adobe`, `Mozilla`, `BraveSoftware`) are opened one level down while leaving the root alone if other products remain. Coverage includes Darwin user caches, cookies, `DiagnosticReports`, plug-ins, QuickLook, audio plug-ins, orphaned installer receipts, and orphaned Homebrew Caskroom entries (**Guaranteed** under `Receipts`, with related `zap.trash` paths as **Very Likely**).

Each orphan is scored using evidence-based analysis (bundle ID, plist presence, container paths, file patterns) and assigned a confidence tier:

| Tier | Meaning |
|---|---|
| Guaranteed | Direct evidence; selected by default |
| Very Likely | Strong evidence; selected by default |
| Possible | Visible in standalone results; starts unchecked for manual review |
| Ignore | Not a candidate |

`Guaranteed` and `Very Likely` start selected; `Possible` is visible and starts unchecked. One unmovable file no longer cancels the batch. `OrphanScanner` checks Homebrew Cellar/`opt` and `Program`/`ProgramArguments` executables so active `homebrew.mxcl.*`, `homebrew.cask.*`, MacPorts, and Nix services are not flagged as leftovers. Shared system containers (`tvappservices.*`) and shared crash/telemetry/updater SDKs (`io.sentry`, `com.plausiblelabs.crashreporter`, `com.google.keystone`, `com.crashlytics.*`) are also guarded against false positives. Cleanup falls back to privilege escalation when system-owned leftovers require it.

### User-Data & Vendor-Shared Review Checks

`LeftoverReviewClassifier` and `VendorSharedData` (shared by the Leftovers tab and post-uninstall sheet) keep items unchecked with a stated reason when removing them could destroy user data or break another installed app:

- Licenses, game saves, keys/credentials, VM disks, documents, and databases
- Files shared with another installed app from the same vendor
- Unverified large directory trees (walk cap: 5,000 entries)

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
2. The three-stage bundle-first pipeline runs (graceful quit up to 10 s → `launchd` bootout → bundle-first removal with a single admin prompt if needed)
3. Files are removed by category, with per-file error reporting (including `failedDeletions` if an external volume is read-only or ejected, and direct links to **App Management** or **Full Disk Access** on permission failures)
4. If leftovers remain after uninstall, the post-uninstall leftovers sheet appears
5. If system daemons, `.kext`/`.systemextension` bundles, privileged helpers, or hardware plug-ins were removed, a restart recommendation banner appears
6. Remaining items are reported in the summary if any were skipped
