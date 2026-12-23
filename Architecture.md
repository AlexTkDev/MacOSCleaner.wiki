## Project Structure

```
MacOSCleaner/
├── App/                 App lifecycle, RootView, NavigationRailView, WorkspaceStore, ResourceModeBannerView
├── Features/            Feature modules (one per capability)
├── Domains/             Domain logic (cleanup engine, process management, startup services)
├── Infrastructure/      SafetyManager, TrashManager, CommandRunner, UserShellEnvironment, ScanResourcePolicy, BoundedConcurrency, DarwinUserDirectories, FDAAccessMatrix, UserScanExclusions, VirtualizationAppProfile, FolderScanURL, MachTime, ScanActivity, AppIconCache, CrashSignalHandler, SpotlightMetadata, scanners, caches
├── Models/              Shared data models and navigation definitions
├── SharedViews/         Reusable UI components (WorkspaceHeaderBar, GlassPillPicker, CompactSearchField, CachedFileIconView, ScanStatusPill, FDAAccessBanner, FolderScanIdleViews)
├── Resources/           Localized strings (14 languages), catalog data
├── project.yml          XcodeGen project definition
└── scripts/             Build-time tools
```

## Features

Each feature is a self-contained module:

- `Dashboard` — live progressive `DiskRingsChartView` (`DiskSpaceMetrics` with Finder-matching `volumeAvailableCapacityForImportantUsage`, `DiskVolumeInfo`, **Used** / **Free** / **Purgeable** / **Available**, `% Used`, category counters, 30 FPS orbital ring sweeps with Reduce Motion support, category updates capped at ~4–5 Hz / 220 ms), startup auto-scan waiting for the first Dashboard update, system info, `CleanupCardView` (category-colored icons, relative timestamps, proportional freed-space bars, deleted share of scope, top two breakdown items, trigger and deletion-mode chips `Trash` / `Permanent` / `Mixed`, cleanup count badge, click-to-history navigation), and History window (`⌘Y`)
- `Cleanup` — `CleanupIdleView` (Ready to Clean + 4 base cards), scan UI (base + extended), `CleanupEventBatcher` (120 ms off-main batches + synchronous `drain()`), `O(1)` path-set deduplication in `CleanupItemManager`, single adaptive 30 FPS `AnimatedScanView`, timeout retries (`2×` timeout) and `isSizeUnknown` fallback, `freedBytesTally` cancellation accounting, post-cleanup system restart recommendations, adaptive debug log panel
- `DiskAnalyzer` — `DiskAnalyzerIdleView` (drag-and-drop + Quick Locations), on-demand folder scanning with breadcrumb navigation, pinned category filter picker, honest APFS sizing, immediate nested delete updates and parent recalculation, permission-skip and exclusion reporting, external volume support, Quick Look preview, search
- `Duplicates` — `DuplicatesIdleView` (drag-and-drop + Quick Locations), `DuplicatePreviewSupport`, duplicate detection with master-detail review UI, `APFSStorageIdentity` (clones/hardlinks), pre-delete re-hashing, dataless iCloud skip protection, and high-resolution photo previews
- `Uninstaller` — `UninstallerViewModel` (`AppSortOption`, `AppFilterOption`, Reset App Data), `UninstallerChrome`, `ResidualScanIndex` single-pass indexing, `NestedBundleIdentifiers`, `HomebrewCaskCatalog` (offline `cask.jws.json` + Caskroom), `LeftoverReviewClassifier`, `VendorSharedData`, `BoundedConcurrency.map` driven by `ScanResourcePolicy`, in-process `SecStaticCode` (`CodesignCache`), bounded `PlistContentCache` / `DirectorySizeCache` / `LSRegisterCache`, `DeletionPolicy`, Dock tile cleanup (`DockTileManager`), inline TCC chips, `OrphanScanner` (`OrphanGroup`, vendor-hub descent, Homebrew/MacPorts/Nix and SDK guards), bundle-first single-prompt admin removal, post-uninstall leftovers sheet, helper-app collapsing, restart banner for system components
- `Privacy` — TCC permissions (`TCCService`, `TCCDatabaseStatus`), on-demand network socket snapshots (`NetworkSnapshotService`) with pinned filter picker, browser extensions (`BrowserExtensionScanner.scanAllWithStatus` with `deniedBrowsers`), render-time localization via `PrivacyNotice`
- `Updates` — in-app update notification sheet, update prompt controller
- `Processes` — process list and control, conditional **AI & MCP Orphans** filter pill and subprocess tree UI
- `StartupServices` — LaunchAgents, LaunchDaemons, and BTM Login Items (`sfltool dumpbtm`), `SecStaticCode` verification, service deletion (keeping open regular apps running)
- `Settings` — modular settings UI including **Scan Performance** (`ScanResourceMode`, `HardwareProfile`, `SystemPowerState`), **Scan Exclusions** (`UserScanExclusions`), `LargeFileSizeThreshold`, `AIProcessIdleThreshold`, redesigned `SettingsAboutView`, and `AppleIntelligenceStorageReader`
- `AppIntents` — Siri/Shortcuts integration (`IntentCleanupRunner`, `CleanOrphanedAIAgentsIntent`)
- `Permissions` — `FDAAccessMatrix` (`FDAScope`, `FDAAccessStatus`), drag-and-drop Full Disk Access guidance, **Show in Finder**, and prompts

## Domains & Infrastructure

- **Cleanup** — `CleanupEngine` (per-category logic), `CleanupCoordinator` (orchestration, app soft-quit, review-only leaf selection), `DuplicateFinderEngine` (`APFSStorageIdentity`, pre-delete re-hash), `TimeMachineScanner`, `SystemMaintenanceService` (Touch ID for `sudo` check, Spotlight reindex `mdutil -E -i on /`, Gatekeeper cache purge `spctl --purge`, `loginwindow` restart request), `TransactionJournal`, registry types
- **ProcessManagement** — `ProcessManager`, `AppQuitter` (10-second graceful quit, never force-quits), `ProcessSafetyPolicy` (protected process blocklist), `AIProcessModels`, `AIProcessScanner`, `AIProcessTerminator`, `ProcessSignatureRegistry`
- **StartupServices** — `LaunchServiceManager` (keeps open regular apps running on disable/remove), `LaunchdControl` (bootout/disable, `systemBootoutCommand`, `pkgutilForgetCommand`)
- **Infrastructure** — `ScanResourcePolicy` & `ScanResourcePolicyCenter` (`@TaskLocal ScanResourcePolicy.active`, `HardwareProfile` via `sysctlbyname`, `SystemPowerState` Low Power / thermal step-down), `BoundedConcurrency`, `ScanActivity`, `BlockingIO` (dedicated concurrent `DispatchQueue` honoring `DispatchQoS` with `CancellationFlag`), `SafetyManager` (`isProtectedFontOrIconPath`, strict allowed roots, and external-volume rules blocking volume roots, Time Machine backups, `.Spotlight-V100`, `.Trashes`), `DarwinUserDirectories` (per-user `…/C`, `…/T`, `…/X` resolution and protection), `FDAAccessMatrix`, `UserScanExclusions`, `VirtualizationAppProfile`, `FolderScanURL`, `MachTime`, `TrashManager` (`trashItem(at:)` default, opt-in `removeItem(at:)` off `@MainActor`, classified `TrashError`), `UserShellEnvironment` (single-flight login-shell `PATH` probe with 3s timeout, 60s fallback retry, `/usr/bin/env` execution, `fish`/`nushell` `-l -c` + `ShellQuoting`), `CommandCache` (caches found tools only), `LiquidGlass+Compatibility` (`rowButtonStyle()`, `GlassPillPicker(surface: .content)`), `AppIconCache` (off-main `RenderGate` max 4 concurrent, 64/128px downsampling, 512 entries / 32 MB cap), `FileManager+Size` (iterative POSIX `fstatat` sizing with `SF_DATALESS` skipping and inode cycle protection), `SpotlightMetadata` (nil-safe `MDItemCreate` wrapper with `contentAccessDate` fallback), `CrashSignalHandler` (async-signal-safe `SIGABRT`/`SIGSEGV`/`SIGBUS` handling), `PosixScanner`, `ProjectArtifactRules`, `ZipCentralDirectoryInspector`, `CommandRunner`, `UpdateChecker`, `PermissionsManager`

## Path Registry

The cleanup and uninstaller databases are a private catalog (not committed to the public repository):

- `engine_paths.json` — 2,640 path definitions for 311 apps and 117 toolchains, version 3.0 format
- `ui_metadata.json` — display names, icons, difficulty ratings
- `catalog_policy.json` — policy file validated at build time; required together with the other two files

At build time they are packed into a binary catalog asset (`PrivateCleanupCatalog.dataset`) by `scripts/generate_cleanup_paths.swift`, which writes and verifies the packed asset. Public builds without the source files use the compiled fallback catalog (`EmbeddedCleanupPaths`).

### Path Template Tokens

Paths are stored as templates with tokens resolved at runtime:

| Token | Resolves to |
|---|---|
| `<APP_SUPPORT>` | `~/Library/Application Support` |
| `<CACHES>` | `~/Library/Caches` |
| `<PREFS>` | `~/Library/Preferences` |
| `<CONTAINERS>` | `~/Library/Containers` |
| `<GROUP_CONTAINERS>` | `~/Library/Group Containers` |
| `<LOGS>` | `~/Library/Logs` |
| `<SAVED_STATE>` | `~/Library/Saved Application State` |
| `<HOME>` | `~` |
| `<USER_LIB>` | `~/Library` |
| `<USER_CACHE>` | `~/.cache` |
| `<USER_CONFIG>` | `~/.config` |
| `<USER_LOCAL_SHARE>` | `~/.local/share` |
| `<VAR_FOLDERS>` | `/private/var/folders` |
| `<SYS_LIB>` | `/Library` |
| `<SYS_APP_SUPPORT>` | `/Library/Application Support` |
| `<SYS_LAUNCH_AGENTS>` | `/Library/LaunchAgents` |
| `<SYS_LAUNCH_DAEMONS>` | `/Library/LaunchDaemons` |
| `<SYS_PRIV_HELPERS>` | `/Library/PrivilegedHelperTools` |
| `<SYS_CACHES>` | `/Library/Caches` |
| `<SYS_PREFS>` | `/Library/Preferences` |
| `<SYS_LOGS>` | `/Library/Logs` |

### Path Purposes

| Purpose | Meaning |
|---|---|
| `cache` | Regenerable, cleaned by default |
| `app_data` | Uninstall-only, never touched by cleanup |
| `shared` | Shared with other apps, never automatic |
| `user_content` | Personal content, opt-in only |

## App Intents

The `AppIntents` feature declares six intents exposed to Siri/Shortcuts/Automator: clean developer caches, clean a category, get storage status, run scheduled cleanup, empty Trash, and reclaim orphaned AI & MCP memory (`CleanOrphanedAIAgentsIntent`). Mutating intents require system authentication. Each can be toggled in Settings → Automation. See [[Siri & Automation]].

## Root View

The app uses a compact `48pt` Liquid Glass navigation rail (`NavigationRailView` inside `GlassEffectContainer`): Dashboard, Cleanup, Disk Space, Duplicates, Uninstaller, Processes, Startup Services, Privacy, Settings — mapped to `⌘1`–`⌘9`. On feature views (Privacy, Startup Services, Cleanup, Uninstaller, Dashboard, Disk Analyzer), `GlassEffectContainer` is scoped strictly to pinned headers and footers while scrollable lists live outside so glass controls clip cleanly during scrolling on macOS 27.2.1+. Long-lived `WorkspaceStore` anchors feature view models in `RootView` so tab switches and language reloads preserve cached scan results without re-scanning, and `RootView` coordinates display of the one-time `ResourceModeBannerView` when `Economy` is auto-selected.

## Threading & Swift 6

Domain logic uses Swift actors (`CleanupCoordinator`, `DuplicateFinderEngine`, services). Root scan workers launch via `Task.detached` with the active `ScanResourcePolicy` priority rather than inheriting `@MainActor` `.userInitiated` QoS, engine events batch off `@MainActor` via `CleanupEventBatcher`, and blocking filesystem traversals plus Trash operations run on the dedicated `BlockingIO` `DispatchQueue` off Swift Concurrency's cooperative pool. The project is built with Swift 6 language mode and strict concurrency checking (`SWIFT_STRICT_CONCURRENCY: complete`).

## Build System

XcodeGen (`project.yml`) generates the Xcode project. A pre-build script validates the private catalog (all three JSON files required together for maintainer builds) and verifies the packed asset; public builds fall back to the embedded catalog. See [[Building from Source]].
