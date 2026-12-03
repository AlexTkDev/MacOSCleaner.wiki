Smart Cleanup scans the system for cache files, temporary data, logs, and other removable content. Categories run according to the active Scan Performance mode (`Economy` or `Power`).

## Scan Database

Cleanup paths come from a two-level database (`engine_paths.json` + `ui_metadata.json`, validated against `catalog_policy.json`) compiled into the app at build time:

- 2,422 path definitions
- 305 applications
- 105 CLI toolchains

Paths use tokenized templates (`<CACHES>`, `<APP_SUPPORT>`, `<CONTAINERS>`, etc.) resolved at runtime.

## Scan Modes

The Cleanup page has two sections:

- **Base cleanup (default)** — System Cache, App Logs, Browser Cache, and Trash (if enabled in settings). Ready to run without configuration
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
2. **Scanning** — categories scan under the active `ScanResourcePolicy` (`xcode-select -p` and `simctl` availability are checked beforehand so Macs without Xcode do not get spurious Command Line Tools install popups). Timed-out categories retry once sequentially at `2×` timeout; directory sizing clears the path cache and retries once at `2×` timeout before marking entries **Size unknown** (`isSizeUnknown`, unselected by default) instead of silently dropping them. Progress shows step count and current task; `WorkspaceStore` preserves scan results across tab switches
3. **Preview** — results grouped by category. Each item shows size (or **Size unknown**), risk level, and modification date (`Review manually` entries in Dynamic Cache Discovery are deduplicated; non-deletable review items do not inflate parent group sizes or alter parent risk ratings)
4. **Execute** — selected items (including explicitly selected size-unknown paths and review targets, which clean within timeout and log `removed (size unknown)`) are moved to macOS Trash (`trashItem(at:)`) by default for recoverable deletion; permanent removal (`removeItem(at:)`) is strictly opt-in (via Settings → Cleanup). Direct-command categories (package managers, Docker, iOS Simulators, Time Machine Snapshots, DNS flush) run each tool's native command instead of moving files to Trash. Unselected `~/Library/Caches` entries are skipped before sizing. Cancelling mid-run preserves completed categories, already-freed bytes (`freedBytesTally`), and accurate `.trash` vs `.permanent` transaction records. Trash is emptied at the end of the operation only when enabled
5. **Complete** — summary of freed space (including APFS reclaimable space delta after permanent deletions), cleaned items, skipped paths, a partial-cleanup reason when some items could not be removed, and a post-cleanup system restart card when recommended via the standard `loginwindow` restart dialog

## Risk Levels

| Badge | Meaning |
|---|---|
| Safe | Temporary data, safe to remove |
| Moderate | May affect app startup speed |
| Dangerous | May reset app preferences or require re-login |
| Protected | System-protected path, cannot be deleted |

## Selection

Nothing is deleted automatically. Risky and personal-content categories (`Old Backups`, `iOS Backups`, `AI Models & LLM Data`, `Installer Packages`, `Large files`, `Project Build Artifacts`) plus `Docker` and `iOS Simulators` start unselected and require explicit confirmation. Categories with a purple "DEV" badge are developer-related caches.

## Additional Options

Toggle these before scanning:

- `.DS_Store` files
- Time Machine Snapshots (thinning, requires administrator password)

## Review-Only Categories

These are deselected by default and require explicit item selection: `Old Backups`, `iOS Backups`, `AI Models & LLM Data` (Claude Code, Ollama, MLX, Hugging Face, WhisperKit), `Installer Packages` (`.dmg`, `.pkg`, `.iso`, plus `.zip` central-directory inspection without mounting), `Large files`, and `Project Build Artifacts` (verified by sibling project markers). `Docker` and `iOS Simulators` also start unselected.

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

All cleanup operations go through `SafetyManager`, which enforces strict allowed roots and blocks `/System`, `/usr`, `/bin`, `~/.ssh`, IDE settings, `/Volumes` roots, and other critical paths. `SafetyManager.isProtectedFontOrIconPath` blocks macOS font/icon caches (`com.apple.fontd`, `com.apple.fontregistry`, `com.apple.ats`, `com.apple.iconservices`, `com.apple.iconservices.store`) and `/Library/Fonts` / `~/Library/Fonts` during scan and cleanup, and per-user Darwin `…/C` and `…/X` directories are blocked during cleanup. Browser cleanup is limited to exact cache templates per bundle ID so profiles and extensions stay deselected. Symlinks are validated immediately before deletion. Files are trashed, not permanently deleted; `~/.Trash` itself is never deleted.

## Debug Mode

When enabled in Settings, a log panel is available during and after cleanup, with script output, error details, and a copy-to-clipboard action.
