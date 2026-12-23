Features in MacOSCleaner v3.2.0.

## Smart Cleanup

Scans 41 categories using a database of 2,640 path definitions covering 311 apps and 117 CLI toolchains, governed by app-wide **Scan Performance** modes (`Economy` and `Power`) with automatic hardware selection, Low Power/thermal step-down, and user scan exclusions (`UserScanExclusions`). Covers base cleanup (system caches, app logs, browser caches using exact cache templates per bundle ID so profiles and extensions stay deselected), safe **Select All** (Safe and Rebuildable only; never User Data), per-device `iOS Backups` (`Info.plist`/`Manifest.plist`) plus `.ipsw` firmware, rebuilt `Large files` (`50` / `100` / `500 MB` thresholds with Spotlight last-opened age), review-only `brew autoremove --dry-run`, aged project-local build artifacts (verified by sibling project markers, including Elixir, .NET, and Godot), forgotten installer images (`.dmg`, `.pkg`, `.iso`, and `.zip` central-directory inspection without mounting), local AI models (Claude Code, Ollama, MLX, Hugging Face, WhisperKit; skips symlinks), SwiftUI Previews in `iOS Simulators`, and safe Time Machine snapshot thinning (`thinlocalsnapshots`). Checks `xcode-select -p` and `simctl` availability before invoking `xcrun` to avoid spurious Xcode CLT prompts. Includes timeout retries (`2×` timeout) with **Size unknown** (`isSizeUnknown`) fallback, `SafetyManager` protection for macOS font/icon caches and per-user Darwin directories, `VirtualizationAppProfile` isolation, 10-second graceful app quit without force-quit (`AppQuitter`), accurate cancellation logging, post-cleanup system restart recommendations via the `loginwindow` restart dialog, APFS reclaimable space delta after permanent deletions, adaptive debug log panel, and a cleanup history window (`⌘Y`). See [[Smart Cleanup]].

## Duplicate File Finder

Master-detail split interface (`HSplitView`) with a drag-and-drop idle screen, **Quick Locations**, thumbnails, Original/Duplicate badges, and a sticky action bar. Staged detection pipeline: file size → 4 KB header hash → full SHA-256. Uses `APFSStorageIdentity` (allocated size, `lstat`, APFS clone attributes) to mark **APFS Clone** and **Hardlink** items and report `0 B` saved for shared blocks when deleting only part of a group. Re-hashes files before removal, skips changed files, and always keeps at least one intact copy. Skips dataless iCloud items and honors `UserScanExclusions`. Supports Quick Look previews (Space), high-resolution photo previews, middle-truncation path formatting, and smart selection actions (`Select All Duplicates`, `Deselect All`). External volumes are scanned only when explicitly selected. Moves selected files to Trash by default. See [[Duplicate File Finder]].

## Disk Space Analyzer

On-demand folder drill-down with a drag-and-drop idle screen, **Quick Locations**, breadcrumb navigation, honest APFS allocated block sizing (`totalFileAllocatedSizeKey`), symlink skipping, hardlink inode deduplication, recursive category filters (Videos, Audio, Photos, Apps, Documents, Archives — excluding `.framework`/`.dSYM`/document bundles from Apps), and search. Deleting nested files while a category filter is active updates the list immediately and recalculates parent folder sizes; banners confirm Trash, permanent deletion, or exact `TrashError` reasons. Volume and home scans list permission-skipped folders, count user-excluded folders (`UserScanExclusions`), and report hidden/unscanned space. Supports user-selected folders on external volumes (while blocking volume roots, Time Machine backups, and OS metadata folders). Preview files with Quick Look (Space). Dataless iCloud items are skipped for safety. See [[Disk Space Analyzer]].

## Application Uninstaller

Forensic residual detection across 30 evidence types (Bundle ID, Team ID, Spotlight metadata, Launch Services, nested bundle IDs, local Homebrew `cask.jws.json` `zap.trash`) and 2,640 cataloged remnant paths, including `/Applications`, `~/Applications`, writable external `/Volumes/.../Applications`, and symlinked `.app` bundles. Uses a single-pass indexed deep scan (`ResidualScanIndex`), `ScanResourcePolicy`-bounded concurrency, in-process `SecStaticCode` signature checks, lazy off-main `AppIconCache`, iterative POSIX `fstatat` directory sizing, Spotlight-off resilience (`SpotlightMetadata`), and `UserScanExclusions`. 3-stage bundle-first pipeline: graceful quit (10-second timeout, never force-quits) → `launchd` helper bootout → file removal (batched into a single admin password prompt for root-owned `.pkg`/App Store bundles, system `LaunchDaemons`, and `pkgutil --forget`; `TrashError` alerts link to **App Management** and **Full Disk Access**). Protects multi-version apps, adds sorting (size, oldest last-used, name), filters (**All**, **Unused** 3/6/12 months, **Intel / Rosetta**), and **Reset App Data** (clears selected data while keeping the `.app`, Dock icon, and receipt). Standalone **Leftovers** groups results by app (`OrphanGroup`) with tri-state checkboxes, Confidence/Size sorting, visible unchecked **Possible** tier, vendor-hub descent, orphaned Homebrew Caskroom detection, and `LeftoverReviewClassifier`/`VendorSharedData` guards so licenses, saves, credentials, VM disks, documents, databases, and vendor-shared files are never preselected. Includes automatic Dock icon cleanup (`com.apple.dock`), inline TCC chips, Intel-only badges, browser profile/extension preservation, and restart banner for system components. See [[Application Uninstaller]].

## Privacy Inspector

Audits user and system TCC permissions (read-only SQLite URI `?mode=ro&immutable=1`) with verified user-permission reset via `tccutil reset`, captures on-demand active socket snapshots via `libproc` (`proc_pidfdinfo`) for current-UID processes alongside static `Info.plist` network indicators with a pinned filter picker, and lists Safari, Chrome, Edge, Brave, Arc, and Firefox extensions with localized name resolution, render-time banner/status localization (`PrivacyNotice`), permission-denied browser reporting (`deniedBrowsers`), and permission risk classification. See [[Privacy Inspector]].

## Siri & Automation

Six App Intents for Siri, Shortcuts, and Automator: clean developer caches, clean a category, get storage status, run scheduled cleanup, empty Trash, and reclaim orphaned AI & MCP memory (`CleanOrphanedAIAgentsIntent`). Sensitive intents require authentication. See [[Siri & Automation]].

## Process Manager

Live CPU and memory monitoring with termination safeguards for critical system processes (`kernel_task`, `launchd`), chunked lazy loading (`LazyVStack`), and configurable refresh/sort settings. Flat or Grouped view. Whitelist and Blacklist prevent accidental termination. Includes on-demand **AI & MCP Orphans** detection (`libproc` + `sysctl(KERN_PROCARGS2)` reading `argc/argv` only, never `envp`) with a conditional filter pill, subprocess trees, bottom-up 3-step shutdown (`pbi_start_tvsec` PID-reuse guard), and configurable idle threshold (`2h` / `4h` / `8h` / `Never`). See [[Process Manager]].

## Startup Services

Scans LaunchAgents, LaunchDaemons, and BTM Login Items (`sfltool dumpbtm`). Categorizes into User, Third-party, and System services, verifies `SecStaticCode` signatures and notarization (`Needs Attention` filter), supports disabling/enabling user agents and background monitors (`launchctl disable`/`bootout`), Show in Finder, and safe service removal. Disabling or removing keeps currently open regular apps running. See [[Startup Services]].

## Apple Intelligence

On-device AI classification with structured verdicts (safe / caution / danger) and streaming explanations for files, apps, processes, and startup services across [[Smart Cleanup]], [[Application Uninstaller]], [[Disk Space Analyzer]], [[Process Manager]], and [[Startup Services]]. Uses `FoundationModels` (requires macOS 26.0+). Fully offline on Apple Silicon. Includes an Apple Intelligence storage overview in Settings → Automation. See [[Apple Intelligence]].

## System Maintenance

Maintenance utilities in Settings → General:

- **Touch ID for sudo** — detects hardware support and current state; provides the command to enable it in Terminal (macOS 26 SIP blocks in-app modification of `/private/etc/pam.d/sudo_local`)
- **Rebuild Spotlight Index** — erases and rebuilds the Spotlight store (`mdutil -E -i on /`), useful when search results are missing or stale
- **Purge Gatekeeper Cache** — clears the Gatekeeper assessment cache (`spctl --purge`) to fix launch errors and stale signatures

Spotlight reindex and Gatekeeper cache purge request administrator authorization.

## Dashboard

Shows live progressive disk usage activity rings (`DiskRingsChartView` with **Used**, **Free**, **Purgeable** + direct **Clean** button, Finder-matching **Available** via `volumeAvailableCapacityForImportantUsage`, `% Used`, volume name and filesystem, **Manage Storage** link, category progress counters, and 30 FPS orbital ring sweeps during scans; 0% animation CPU when idle or with Reduce Motion), system info (model, OS, CPU, RAM), cleanup history, and statistics. Startup auto-scan waits for the initial Dashboard update before starting. Long-lived `WorkspaceStore` preserves scan results across tab switches and language reloads. Recent operations appear in `CleanupCardView` with category-colored icons, relative timestamps, proportional freed-space bars, deleted share of the scanned scope, the two largest breakdown items, trigger and deletion-mode chips (`Trash` / `Permanent` / `Mixed`), a cleanup count badge, and click-to-history navigation (`⌘Y`).

## Localization

The UI is fully translated into 14 languages: English, Русский, Українська, Deutsch, Français, Español, Italiano, 日本語, 简体中文, 繁體中文, 한국어, Polski, Português (Brasil), العربية (with native RTL layout). Dates and byte counts format per language.

## Settings

Modular sidebar with search:

- **General** — language, theme, notifications, automatic/manual update checks, Full Disk Access matrix (`Full` / `Partial` / `None`, drag-and-drop guidance, **Show in Finder**, update re-grant note), System Maintenance (Touch ID for `sudo`, Rebuild Spotlight Index, Purge Gatekeeper Cache), Reset Settings
- **Cleanup** — Scan Performance (`Economy` / `Power` with hardware recommendation badge and important notes), Scan Mode (`Safe` / `Balanced`), Auto-Scan on Startup, **Scan Exclusions** (`UserScanExclusions` with presets for Mail, Messages, iOS Backups, and App Containers), Show Associated Files in Uninstaller, Remove from Dock on Uninstall, Trash behavior (`Empty Trash During Cleanup`, `Bypass Trash on Uninstall`), Project Build Artifacts age threshold (`30`–`180` days, default `60`), Large & Old Files size threshold (`50` / `100` / `500 MB`, default `100 MB`)
- **Automation** — Siri, Shortcuts/Automator, custom Siri commands, Apple Intelligence toggle with model readiness status and storage overview
- **Processes** — refresh interval, sort option, AI & MCP orphan idle threshold (`2h` / `4h` / `8h` / `Never`, default `4h`)
- **Advanced** — Debug Mode, Startup Vendors
- **About** — redesigned view with version, links, privacy guarantees, and known limitations tabs

## Keyboard Shortcuts

`⌘1`–`⌘9` switch sections, `⌘Y` opens cleanup history, `⌘,` opens Settings, `⌘F` searches in Privacy, `Space` opens Quick Look in Disk Space Analyzer and Duplicate File Finder.

## Smart Updates

Automatic background check for new versions via GitHub Releases at startup, with an in-app update sheet (Later / remind for this version). Can be checked manually from the app menu.
