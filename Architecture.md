## Project Structure

```
MacOSCleaner/
├── App/                 App lifecycle, RootView, routing
├── Features/            Feature modules (one per capability)
├── Domains/             Domain logic (cleanup engine, services)
├── Resources/           Localized strings, catalog data
├── project.yml          XcodeGen project definition
└── scripts/             Build-time tools
```

## Features

Each feature is a self-contained module:

- `Dashboard` — disk usage rings, system info
- `Cleanup` — scan UI, cleanup execution, history
- `DiskSpace` — folder analyzer
- `Duplicates` — duplicate file detection
- `Uninstaller` — app removal with deep scan, orphan detection with evidence scoring, post-uninstall leftovers sheet, helper-app collapsing
- `Updates` — in-app update notification sheet, update prompt controller
- `DiskAnalyzer` — folder scanning with breadcrumb navigation, Quick Look preview, search, orphan detection with evidence scoring, post-uninstall leftovers sheet, helper-app collapsing
- `Updates` — in-app update notification sheet, update prompt controller
- `Processes` — process list and control
- `StartupServices` — launch agent management
- `Settings` — modular settings UI
- `AppIntents` — Siri/Shortcuts integration

## Domains

- **Cleanup** — `CleanupEngine` (per-category logic), `CleanupCoordinator` (orchestration), `SafetyManager` (path protection), `DuplicateFinderEngine`, `SystemMaintenanceService` (Touch ID for sudo, Spotlight reindex), registry types
- **Services** — `SystemInfoService`, `NetworkService`, `UpdateService`, `ProcessService`, `StartupServicesScanner`
- **Storage** — `StorageInfoService` (disk usage)

## Path Registry

The cleanup and uninstaller databases live in `Resources/`:

- `engine_paths.json` — 1,770 path definitions for 251 apps and 66 toolchains, version 3.0 format
- `ui_metadata.json` — display names, icons, difficulty ratings (4,200 lines)

Both files are packed at build time into a binary catalog asset (`PrivateCleanupCatalog.dataset`) by `scripts/generate_cleanup_paths.swift`, which also verifies the packed asset matches the source files.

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

The `AppIntents` feature declares four intents exposed to Siri/Shortcuts/Automator: clean developer caches, clean a category, get storage status, run scheduled cleanup. Each can be toggled in Settings → Automation. See [[Siri & Automation]].

## Root View

The app uses a top navigation bar (no sidebar): Dashboard, Cleanup, Disk Space, Duplicates, Uninstaller, Processes, Startup Services, Settings. Switching the language reloads the interface via a view identity change.

## Threading & Swift 6

Domain logic uses Swift actors (`CleanupCoordinator`, `DuplicateFinderEngine`, services). The project is built with Swift 6 language mode and strict concurrency checking.

## Build System

XcodeGen (`project.yml`) generates the Xcode project. A pre-build script verifies the private catalog source-of-truth; for public builds without the source files, the fallback compiled catalog is used. See [[Building from Source]].
