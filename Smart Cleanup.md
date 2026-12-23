Smart Cleanup scans the system for cache files, temporary data, logs, and other removable content. Categories run according to the active Scan Performance mode (`Economy` or `Power`).

## Scan Database

Cleanup paths come from a two-level database (`engine_paths.json` + `ui_metadata.json`, validated against `catalog_policy.json`) compiled into the app at build time:

- 2,640 path definitions
- 311 applications
- 117 CLI toolchains

Paths use tokenized templates (`<CACHES>`, `<APP_SUPPORT>`, `<CONTAINERS>`, etc.) resolved at runtime.

## Scan Modes

The Cleanup page opens to a **Ready to Clean** idle screen with two scan scopes:

- **Base cleanup (default)** — four base category cards: System Cache, App Logs, Browser Cache, and Trash (reflects its live Settings state and links directly to Settings → Cleanup). Ready to run without configuration
- **Extended cleanup** — full scan of all 41 categories

## Scan Performance

Configured in **Settings → Cleanup → Scan Performance** and shared across Cleanup, Uninstaller, Disk Space Analyzer, Duplicate File Finder, and Dashboard. Both modes scan the same categories, depth, and safety rules; only CPU priority and parallelism change:

| Mode | QoS Priority | Parallel Categories | Behavior |
|---|---|---|---|
| `Economy` | `.utility` | 1–2 (`min(2, max(1, pCores / 2))`) | Keeps macOS and other apps responsive during scans |
| `Power` | `.userInitiated` | Up to 8 (`min(8, max(2, pCores))`) | Steps down to `Economy` in Low Power Mode or when `thermalState >= .serious` |

On first launch, MacOSCleaner detects CPU architecture, P-core/E-core levels, and physical RAM via `sysctlbyname`, selecting `Economy` on Macs with ≤ 4 P-cores, ≤ 8 GB RAM, VMs without performance levels, or Intel CPUs, and `Power` on higher-core Apple Silicon Macs. When `Economy` is auto-selected, a one-time banner (`ResourceModeBannerView`) appears on first visit to Cleanup, Uninstaller, Disk Space Analyzer, or Duplicate File Finder (not Dashboard, and deferred while Full Disk Access or Update sheets are open) with an **Open Settings** button.

Settings displays a **Recommended for your Mac** badge, a warning when `Power` is selected on `Economy`-recommended hardware, and an **Important notes** block:

- Scanning speed is limited by disk and filesystem I/O, so on base Apple Silicon or Intel Macs `Power` speeds up scans only slightly while noticeably increasing load.
- Without Full Disk Access, protected locations cannot be scanned in any mode.
- Changing the mode during an active scan takes effect on the next scan.

## Scan Process

1. **Idle** — choose additional options and optional categories to include
2. **Scanning** — categories scan under the active `ScanResourcePolicy` while honoring **Scan Exclusions** (`UserScanExclusions`) from Settings → Cleanup. `xcode-select -p` and `simctl` availability are checked beforehand so Macs without Xcode do not get spurious Command Line Tools install popups. Timed-out categories retry once sequentially at `2×` timeout; directory sizing clears the path cache and retries once at `2×` timeout before marking entries **Size unknown** (`isSizeUnknown`, unselected by default) instead of silently dropping them. Progress shows step count and current task; `WorkspaceStore` preserves scan results across tab switches
3. **Preview** — results grouped by category. Each item shows size (or **Size unknown**), risk level, and modification date (`Review manually` entries in Dynamic Cache Discovery are deduplicated; non-deletable review items do not inflate parent group sizes or alter parent risk ratings)
4. **Execute** — before cleaning active app caches, `AppQuitter` asks open apps to quit gracefully (10-second timeout) and never force-quits them. Selected items (including explicitly selected size-unknown paths and review targets, which clean within timeout and log `removed (size unknown)`) are moved to macOS Trash (`trashItem(at:)`) by default for recoverable deletion; permanent removal (`removeItem(at:)`) is strictly opt-in (via Settings → Cleanup). Direct-command categories (package managers, Docker, iOS Simulators, Time Machine Snapshots, DNS flush) run each tool's native command instead of moving files to Trash. Unselected `~/Library/Caches` entries are skipped before sizing. Cancelling mid-run preserves completed categories, already-freed bytes (`freedBytesTally`), and accurate `.trash` vs `.permanent` transaction records. Trash is emptied at the end of the operation only when enabled
5. **Complete** — summary of freed space (including APFS reclaimable space delta after permanent deletions), cleaned items, skipped paths, a partial-cleanup reason when some items could not be removed, and a post-cleanup system restart card when recommended via the standard `loginwindow` restart dialog. After the first cleanup that actually removes files, a one-time Star on GitHub hint appears until dismissed

## Risk Levels

| Badge | Meaning |
|---|---|
| Safe | Temporary data, safe to remove |
| Moderate | May affect app startup speed |
| Dangerous | May reset app preferences or require re-login |
| Protected | System-protected path, cannot be deleted |

## Selection

Nothing is deleted automatically. **Select All** checks only Safe and Rebuildable categories and never auto-selects User Data (`iOS Backups`, `Large files`, `Time Machine Snapshots`, `AI Models & LLM Data`, `Installer Packages`). The `iOS Backups` parent checkbox cannot bulk-select every backup at once, and `Large files` start unchecked. `Old Backups`, `Project Build Artifacts`, `Docker`, and `iOS Simulators` also start unselected and require explicit confirmation. Categories with a purple "DEV" badge are developer-related caches.

## Additional Options

Toggle these before scanning:

- `.DS_Store` files
- Time Machine Snapshots (thinning, requires administrator password)

## Review-Only Categories

These are deselected by default and require explicit item selection:

- `Old Backups`
- `iOS Backups` — reads `Info.plist` and `Manifest.plist` per backup to show device name, model, iOS version, date, encryption status, and allocated size. Also scans `~/Library/iTunes/{iPhone,iPad,Apple TV} Software Updates` directly for `.ipsw` firmware images
- `AI Models & LLM Data` — Claude Code, Ollama, MLX, Hugging Face, WhisperKit; skips symlinks (such as shared HF ↔ LM Studio / MLX links)
- `Installer Packages` — `.dmg`, `.pkg`, `.iso`, plus `.zip` central-directory inspection without mounting
- `Large files` — scans `$HOME` recursively with configurable **50 / 100 / 500 MB** thresholds (default `100 MB`, Settings → Cleanup) and Spotlight last-opened age; skips `~/Library`, `.Trash`, user exclusions, dev trees, app/media bundles, VM disks, iCloud dataless files, and installers
- `Project Build Artifacts` — verified by sibling project markers, including Elixir (`mix.exs`: `_build`/`deps`), .NET (`.csproj`/`.fsproj`/`.sln`: `bin`/`obj`), and Godot (`project.godot`: `.godot`)

`Docker` and `iOS Simulators` (which also includes SwiftUI Previews) start unselected. `Package managers` adds a review-only `brew autoremove --dry-run` entry listing orphaned formulas and their total Cellar size.

## Cleanup History

Every cleanup is recorded (date, freed bytes, trigger, category). Recent operations appear on the Dashboard; the full History window opens with `⌘Y` and supports search and sorting.

Maven (`~/.m2/repository` in Gradle + Maven) and Go module cache (`GOMODCACHE` in Language caches) are enabled by default in `CleanupOptions`. Flutter/Dart caches are covered by `Flutter / Dart`, and aged project-local build folders by `Project Build Artifacts`.

## Path Purposes

Every path in the database is classified:

| Purpose | Meaning |
|---|---|
| `cache` | Regenerable, cleaned by default |
| `app_data` | Uninstall-only, never touched by cleanup |
| `shared` | Shared with other apps, not automatic |
| `user_content` | Personal content, opt-in only |

## Safety

All cleanup operations go through `SafetyManager`, which enforces strict allowed roots and blocks `/System`, `/usr`, `/bin`, `~/.ssh`, IDE settings, `/Volumes` roots, and other critical paths. `UserScanExclusions` (configured in **Settings → Cleanup**) skips user-selected folders and volumes before indexing. `SafetyManager.isProtectedFontOrIconPath` blocks macOS font/icon caches (`com.apple.fontd`, `com.apple.fontregistry`, `com.apple.ats`, `com.apple.iconservices`, `com.apple.iconservices.store`) and `/Library/Fonts` / `~/Library/Fonts` during scan and cleanup, and per-user Darwin `…/C` and `…/X` directories are blocked during cleanup. `VirtualizationAppProfile` isolates Docker Desktop, OrbStack, Podman Desktop, Rancher Desktop, Apple Container (macOS 26+), Parallels, VMware Fusion, VirtualBox, UTM, Multipass, QEMU, Vagrant, Tart, Lima, Colima, Finch, Kiri, and local Kubernetes; external VM data stays opt-in and `kubeconfig` is excluded from Docker cleanup. AI/IDE guards protect VS Code `User/workspaceStorage`, AI agent config/project directories, `User/` folders for forks (Antigravity, Trae, Kiro, VSCodium, Zed threads/db/extensions), and MCP configs/secrets. Dev/DB/game guards protect TablePlus favorites, Poetry virtualenvs, Bun Global Virtual Store (`links/`), Postman `Partitions`/IndexedDB/Local Storage, DBeaver `workspace6`, Epic manifests, SwiftPM security/config, `mise` state/installs, and Unity `.ulf` licenses. Browser cleanup is limited to exact cache templates per bundle ID so profiles and extensions stay deselected. Symlinks are validated immediately before deletion. Files are trashed, not permanently deleted; `~/.Trash` itself is never deleted.

## Debug Mode

When enabled in Settings, a log panel is available during and after cleanup, with script output, error details, and a copy-to-clipboard action.
