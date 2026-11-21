## Project Structure

```
MacOSCleaner/
├── App/                 App lifecycle, RootView, NavigationRailView, WorkspaceStore
├── Features/            Feature modules (one per capability)
├── Domains/             Domain logic (cleanup engine, process management, startup services)
├── Infrastructure/      SafetyManager, TrashManager, CommandRunner, AppIconCache, CrashSignalHandler, SpotlightMetadata, scanners, caches
├── Models/              Shared data models and navigation definitions
├── SharedViews/         Reusable UI components (WorkspaceHeaderBar, GlassPillPicker, CompactSearchField, CachedFileIconView, ScanStatusPill)
├── Resources/           Localized strings (14 languages), catalog data
├── project.yml          XcodeGen project definition
└── scripts/             Build-time tools
```

## Features

Each feature is a self-contained module:

- `Dashboard` — live progressive `DiskRingsChartView` (`Free`/`Total`, `% Used`, category counters, orbital ring sweeps), system info, cleanup history card and History window (`⌘Y`)
- `Cleanup` — scan UI (base + extended), cleanup execution, post-cleanup system restart recommendations, adaptive debug log panel
- `DiskAnalyzer` — on-demand folder scanning with breadcrumb navigation, honest APFS sizing, external volume support, Quick Look preview, search
- `Duplicates` — duplicate detection with master-detail review UI, dataless iCloud skip protection, and high-resolution photo previews
- `Uninstaller` — `UninstallerViewModel`, `ResidualScanIndex` single-pass indexing, in-process `SecStaticCode` (`CodesignCache`), bounded `PlistContentCache` / `DirectorySizeCache` / `LSRegisterCache`, `DeletionPolicy`, Dock tile cleanup (`DockTileManager`), inline TCC chips, `OrphanScanner` with Homebrew/MacPorts/Nix and SDK guards, post-uninstall leftovers sheet, helper-app collapsing, restart banner for system components
- `Privacy` — TCC permissions (`TCCService`), on-demand network socket snapshots (`NetworkSnapshotService`), browser extensions (`BrowserExtensionScanner`)
- `Updates` — in-app update notification sheet, update prompt controller
- `Processes` — process list and control
- `StartupServices` — LaunchAgents, LaunchDaemons, and BTM Login Items (`sfltool dumpbtm`), `SecStaticCode` verification, service deletion
- `Settings` — modular settings UI including `AppleIntelligenceStorageReader`
- `AppIntents` — Siri/Shortcuts integration (`IntentCleanupRunner`)
- `Permissions` — Full Disk Access guidance and prompts

## Domains & Infrastructure

- **Cleanup** — `CleanupEngine` (per-category logic), `CleanupCoordinator` (orchestration, app soft-quit, review-only leaf selection), `DuplicateFinderEngine`, `TimeMachineScanner`, `SystemMaintenanceService` (Spotlight reindex), `TransactionJournal`, registry types
- **ProcessManagement** — `ProcessManager`, `AppQuitter` (3-second graceful quit, then force-terminate), `ProcessSafetyPolicy` (protected process blocklist)
- **StartupServices** — `LaunchServiceManager`, `LaunchdControl` (bootout/disable)
- **Infrastructure** — `SafetyManager` (path protection with strict allowed roots and external-volume rules blocking volume roots, Time Machine backups, `.Spotlight-V100`, `.Trashes`), `TrashManager` (`trashItem(at:)` default, opt-in `removeItem(at:)`), `AppIconCache` (off-main `RenderGate` max 4 concurrent, 64/128px downsampling, 512 entries / 32 MB cap), `FileManager+Size` (iterative POSIX `fstatat` sizing with `SF_DATALESS` skipping and inode cycle protection), `SpotlightMetadata` (nil-safe `MDItemCreate` wrapper with `contentAccessDate` fallback), `CrashSignalHandler` (async-signal-safe `SIGABRT`/`SIGSEGV`/`SIGBUS` handling), `PosixScanner`, `ProjectArtifactRules`, `ZipCentralDirectoryInspector`, `CommandRunner`, `UpdateChecker`, `PermissionsManager`

## Path Registry

The cleanup and uninstaller databases are a private catalog (not committed to the public repository):

- `engine_paths.json` — 2,427 path definitions for 305 apps and 105 toolchains, version 3.0 format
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
| `<USER_CACHE>` | `~/Library/Caches` |
| `<USER_CONFIG>` | `~/.config` |
| `<USER_LOCAL_SHARE>` | `~/.local/share` |
| `<VAR_FOLDERS>` | `/var/folders` |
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

The `AppIntents` feature declares five intents exposed to Siri/Shortcuts/Automator: clean developer caches, clean a category, get storage status, run scheduled cleanup, empty Trash. Mutating intents require system authentication. Each can be toggled in Settings → Automation. See [[Siri & Automation]].

## Root View

The app uses a compact `48pt` Liquid Glass navigation rail (`NavigationRailView` inside `GlassEffectContainer`): Dashboard, Cleanup, Disk Space, Duplicates, Uninstaller, Processes, Startup Services, Privacy, Settings — mapped to `⌘1`–`⌘9`. Long-lived `WorkspaceStore` anchors feature view models in `RootView` so tab switches and language reloads preserve cached scan results without re-scanning.

## Threading & Swift 6

Domain logic uses Swift actors (`CleanupCoordinator`, `DuplicateFinderEngine`, services). The project is built with Swift 6 language mode and strict concurrency checking (`SWIFT_STRICT_CONCURRENCY: complete`).

## Build System

XcodeGen (`project.yml`) generates the Xcode project. A pre-build script validates the private catalog (all three JSON files required together for maintainer builds) and verifies the packed asset; public builds fall back to the embedded catalog. See [[Building from Source]].
