## 3.2.0

Reliability, accuracy, safety, and UI refresh release covering 311 apps, 117 developer toolchains, 2,640 cataloged remnant paths, 6 App Intents, 14 languages, and zero background processes.

- **Uninstaller Reliability & New Features** — bundle-first removal keeps related files, Dock tile, and installer receipt intact if the `.app` bundle cannot be removed. Root-owned `.pkg` and Mac App Store bundles, system `LaunchDaemons`, and `pkgutil --forget` are batched into a single administrator password prompt. Detailed `TrashError` alerts explain what blocked removal and link directly to **App Management** or **Full Disk Access** when missing. One protected leftover no longer aborts the uninstall, and multi-version apps keep going if one version fails (shared data stays for remaining versions). Deep scans cover `Containers`, `Group Containers`, `HTTPStorages`, `WebKit`, `Application Scripts`, `Logs`, and nested `~/.config`, `~/.cache`, and `~/.local/share` consistently, using embedded bundle IDs (`NestedBundleIdentifiers`: `.appex`, `.xpc`, LoginItems, system extensions, `SMPrivilegedExecutables`), kebab/snake/compact name normalization, `LaunchAgents`/`LaunchDaemons` linking by `Program`/`ProgramArguments`, and offline local Homebrew `cask.jws.json` (`zap.trash`) plus Caskroom directories (`HomebrewCaskCatalog`). Adds sorting (size, oldest last-used, name), filters (**All**, **Unused** 3/6/12 months, **Intel / Rosetta**), and **Reset App Data** (clears selected caches, prefs, and containers while keeping the `.app`, Dock icon, and receipt, with its own confirmation, browser-data warning, and history entry). `LeftoverReviewClassifier` and `VendorSharedData` keep licenses, game saves, keys/credentials, VM disks, documents, databases, and files shared with another installed app from the same vendor unchecked for manual review. `AppQuitter` uses a 10-second graceful timeout and never force-quits apps; if an app stays open, uninstall stops without deleting anything
- **Leftovers Overhaul** — ownership matches the specific installed app instead of broad vendor prefixes or generic words. Detects app-named folders, extended reverse-DNS prefixes, `ByHost` UUID plists, `.sfl*` / `.binarycookies` files, and dead `LaunchAgents` whose target executable is gone. Opens vendor hubs (`Google`, `JetBrains`, `Microsoft`, `Adobe`, `Mozilla`, `BraveSoftware`) one level down without touching the root when other products remain. Expands coverage to Darwin user caches, cookies, `DiagnosticReports`, plug-ins, QuickLook, audio plug-ins, orphaned installer receipts, and orphaned Homebrew Caskroom entries (**Guaranteed** under `Receipts`, with related `zap.trash` paths as **Very Likely**). Groups results by app (`OrphanGroup`) with total size, tri-state checkboxes, and **Confidence** / **Size** sorting. **Guaranteed** and **Very Likely** start selected; **Possible** is visible and starts unchecked. One unmovable file no longer cancels the batch
- **AI & MCP Orphan Process Detection (Processes)** — built into **Processes** with no new tab or background monitor. `AIProcessScanner` and `ProcessSignatureRegistry` use Darwin `libproc` and `sysctl(KERN_PROCARGS2)` to inspect candidates, reading only `argc/argv` and never `envp` so API keys and tokens are not read. Skips `launchd` agents, `tmux`/`zellij`/`screen` sessions, and allowlisted servers; checks `fd 0`/`fd 1` pipe state, idle time (`RUSAGE_INFO_V4` + `tty` mtime), and `pbi_uid == getuid()`. Displays a conditional **AI & MCP Orphans** filter pill only when matches exist, showing subprocess trees (`MCP → Chromium`) and project working directories while reusing the existing whitelist and on-device AI explanations. `AIProcessTerminator` shuts down trees bottom-up (leaves → root) with `pbi_start_tvsec` PID-reuse checks (`SIGTERM`, up to 3 s, then `SIGKILL`) and logs reclaimed memory to history. Adds an idle threshold picker in **Settings → Processes** (`2h` / `4h` / `8h` / `Never`, default `4h`) and a **Reclaim Orphaned AI & MCP Memory** App Intent (`CleanOrphanedAIAgentsIntent`, `.requiresAuthentication`)
- **Safer Smart Cleanup & Catalog Expansion (311 Apps, 117 Toolchains, 2,640 Paths)** — **Select All** selects only Safe and Rebuildable categories and never auto-selects User Data (`iOS Backups`, `Large files`, `Time Machine Snapshots`, `AI Models & LLM Data`, `Installer Packages`); the `iOS Backups` parent checkbox cannot bulk-select all backups at once, and `Large files` start unchecked. `iOS Backups` reads `Info.plist` and `Manifest.plist` per device (name, model, iOS version, date, encryption status, allocated size) and checks `~/Library/iTunes/{iPhone,iPad,Apple TV} Software Updates` for `.ipsw` firmware. Rebuilt `Large files` scans `$HOME` recursively with **50 / 100 / 500 MB** thresholds (default `100 MB`) and Spotlight last-opened age, skipping `~/Library`, `.Trash`, user exclusions, dev trees, app/media bundles, VM disks, iCloud dataless files, and installers. Adds a review-only `brew autoremove --dry-run` item, Elixir (`mix.exs`: `_build`/`deps`), .NET (`.csproj`/`.fsproj`/`.sln`: `bin`/`obj`), and Godot (`project.godot`: `.godot`) build artifacts, and SwiftUI Previews in `iOS Simulators`. `AppQuitter` no longer force-quits open apps (10-second timeout), and disabling or removing a Startup Service keeps open regular apps running
- **Honest Disk Numbers (Dashboard, Disk Analyzer & Duplicates)** — Dashboard reads `volumeAvailableCapacityForImportantUsage` to match Finder, breaking storage into **Used**, **Free**, **Purgeable** (with a direct **Clean** button), and **Available**, plus volume name, filesystem, and a **Manage Storage** link; **Recent Operations** shows deleted share of the scanned scope and the two largest breakdown items. Disk Analyzer immediately removes deleted nested files when a category filter is active and recalculates parent folder sizes, shows `TrashError` banners explaining exact failures, and reports folders skipped due to permissions, user-excluded folder count, and hidden/unscanned space. Duplicates switches to `APFSStorageIdentity` (allocated size, `lstat`, APFS clone attributes), marks **APFS Clone** and **Hardlink** items, reports `0 B` saved for shared blocks when deleting only part of a group, re-hashes files before removal, skips changed files, and always keeps at least one intact copy
- **Full Disk Access Matrix & User Scan Exclusions** — `FDAAccessMatrix` probes `Safari`, `Mail`, `Messages`, `iOS Backups`, `App Containers`, and `system TCC` independently and reports **Full**, **Partial**, or **None**. The permissions window supports dragging the app icon directly into Full Disk Access, **Show in Finder**, macOS 27.3 step-1 wording, and the update tip (remove the old entry with `−` and add it back), re-prompting if access drops after an update. `UserScanExclusions` in **Settings → Cleanup** lets users exclude folders or volumes (with quick presets for Mail, Messages, iOS Backups, and App Containers) across Cleanup, Disk Analyzer, Duplicates, and Uninstaller/Leftovers. Privacy → Browser Extensions (`BrowserExtensionScanner.scanAllWithStatus`) reports browsers whose profiles could not be read due to permissions
- **UI Refresh** — new idle screens with drag-and-drop and **Quick Locations** in Disk Analyzer and Duplicates; polished Duplicates master-detail view with thumbnails, Quick Look (`Space`), Original/Duplicate badges, and a sticky action bar. Refreshed Cleanup idle screen with a **Ready to Clean** card, four base category cards (Trash reflects its live Settings state and links there), and `.DS_Store` / Time Machine Snapshots toggles. Uninstaller & Leftovers add an `.app` drop zone, `Safe`/`Balanced` mode pill linking to Settings, hover-styled **Explain** AI button, compact TCC chips, sticky bottom bars, and a Leftovers idle screen with confidence-level legend. Redesigned **Settings → About** with privacy guarantees and known limitations tabs. One-time Star on GitHub hint appears after the first cleanup that actually removes files, persists across tab switches until dismissed, and fixes Light Mode contrast and RTL layout
- **Expanded Safety & Tool Coverage** — `VirtualizationAppProfile` and cross-vendor isolation cover Docker Desktop, OrbStack, Podman Desktop, Rancher Desktop, Apple Container (macOS 26+), Parallels, VMware Fusion, VirtualBox, UTM, Multipass, QEMU, Vagrant, Tart, Lima, Colima, Finch, Kiri, and local Kubernetes; external VM data stays opt-in and `kubeconfig` is excluded from Docker cleanup. Protects VS Code `User/workspaceStorage`, AI agent config/project directories, `User/` folders for forks (Antigravity, Trae, Kiro, VSCodium, Zed threads/db/extensions), and MCP configs/secrets; skips symlinks when cleaning AI models (HF ↔ LM Studio / MLX); adds safe caches for Kiro, Goose, Junie, Amp, OpenCode CLI, oMLX, Exo, Claude Code, Codex, Gemini CLI, Hugging Face Xet, and MCP (`_npx`, `uv`). Protects TablePlus favorites, Poetry virtualenvs, Bun Global Virtual Store (`links/`), Postman `Partitions`/IndexedDB/Local Storage, DBeaver `workspace6`, Epic manifests, SwiftPM security/config, `mise` state/installs, Unity `.ulf` licenses, and registry keys/configs; adds Beekeeper Studio, Yaak, SDKMAN!, Volta, and `golangci-lint`

## 3.1.0

Performance, resource control, safety, and stability release: unified `Economy` and `Power` Scan Performance modes, offloaded blocking I/O and single-probe shell execution, font/icon cache removal and protection, per-user Darwin guards, refreshed Dashboard operations cards, Liquid Glass scroll clipping fixes, and live Privacy localization.

- **Scan Performance Modes (`Economy` & `Power`)** — unified `ScanResourceMode` and `ScanResourcePolicy` under **Settings → Cleanup → Scan Performance**, shared across Cleanup, Uninstaller, Disk Analyzer, Duplicates, and Dashboard (`ScanResourcePolicyCenter`, `@TaskLocal ScanResourcePolicy.active`). Both modes scan identical categories, depth, and safety rules: `Economy` uses `.utility` QoS and 1–2 parallel categories (`min(2, max(1, pCores / 2))`), while `Power` uses `.userInitiated` QoS and up to 8 parallel categories (`min(8, max(2, pCores))`), stepping down to `Economy` in Low Power Mode or when `thermalState >= .serious` (`.serious` or `.critical`). Hardware auto-selection via `sysctlbyname` picks `Economy` on Macs with ≤ 4 P-cores, ≤ 8 GB RAM, VMs without performance levels, or Intel CPUs, and `Power` on higher-core Apple Silicon Macs. Includes a one-time `ResourceModeBannerView` on first entry to Cleanup, Uninstaller, Disk Analyzer, or Duplicates (not Dashboard, deferred while FDA or Update sheets are open) with an **Open Settings** action, a **Recommended for your Mac** badge, a `Power` warning on `Economy`-recommended Macs, and an **Important notes** block across all 14 languages
- **Timeout Retries & Unknown-Size Handling** — timed-out categories retry once sequentially at 2× timeout; directory sizing (`getDirectorySizeWithTimeout`) invalidates the path cache and retries once at 2× timeout before marking entries **Size unknown** (`isSizeUnknown`, unselected by default) instead of silently dropping them. Explicitly selected size-unknown paths and review targets still clean within the timeout and log `removed (size unknown)`
- **Responsiveness, Offloaded I/O & Single-Probe Shell** — root scan workers run via `Task.detached` with policy priority (preventing `@MainActor` `.userInitiated` QoS escalation). `CleanupEventBatcher` applies engine events in 120 ms batches plus synchronous `drain()`, `CleanupItemManager` uses `O(1)` path-set deduplication and incremental totals, Dashboard category updates cap at ~4–5 Hz (220 ms), `FileManager.trashItem` and `permanentlyDelete` run off `@MainActor` via `BlockingIO`, `AnimatedScanView` renders a single adaptive 30 FPS instance (paused with Reduce Motion), and startup auto-scan waits for the initial Dashboard update. Blocking traversals run on a dedicated concurrent `BlockingIO` `DispatchQueue` with `CancellationFlag` and `PosixScanner` concurrency limits; post-deletion walks are replaced by summing actually deleted item sizes (invalidating caches before measuring CLI package managers). `UserShellEnvironment` prewarms on launch and resolves `PATH` once per session via a single-flight login-shell probe (3s timeout, marker-delimited parsing, 60s retry on fallback), running standard CLI tools via `/usr/bin/env` with cached `PATH` and policy QoS. `CommandCache` caches only found tools, and `fish`/`nushell` execute via `-l -c` with `ShellQuoting.fishQuoted`, `nuQuoted`, and `isSafeNuCommandName`
- **Font Cache Removed & Protected (41 Categories, 2,422 Paths)** — removed the `atsutil` Font Cache cleanup category and its restart-required prompt to prevent font and icon rendering corruption. `SafetyManager.isProtectedFontOrIconPath` blocks macOS font/icon caches (`com.apple.fontd`, `com.apple.fontregistry`, `com.apple.ats`, `com.apple.iconservices`, `com.apple.iconservices.store`) and `/Library/Fonts` / `~/Library/Fonts` during scan and cleanup
- **Per-User Darwin Guards & Cleanup Accuracy** — `DarwinUserDirectories` resolves per-user `…/C`, `…/T`, and `…/X` directories alongside `NSTemporaryDirectory()`. `FileSystemContext` permits current-user `…/C` and `…/X` for Uninstaller inspection while `SafetyManager` protects `/var/folders`, `/private/var/folders`, root `…/C`/`…/X` directories, all `…/C`/`…/X` paths during Cleanup, and `com.apple.*` entries during Uninstall. Cancelling a cleanup run preserves completed categories and already-freed bytes (`freedBytesTally`), records `.trash` vs `.permanent` transaction modes when cancelled before emptying Trash, and writes a single category record even when interrupted mid-category. Unselected `~/Library/Caches` entries are skipped before sizing and excluded from logs/skipped counts; non-deletable review items do not inflate parent group sizes or alter parent risk ratings
- **Liquid Glass Scroll Clipping & Dashboard Polish ([#45](https://github.com/AlexTkDev/MacOSCleaner/issues/45))** — scoped `GlassEffectContainer` strictly to pinned headers and footers in Privacy, Startup Services, Cleanup, Uninstaller, Dashboard, and Disk Analyzer (macOS 27.2.1+), added `rowButtonStyle()` for scrollable rows/cards and `GlassPillPicker(surface: .content)` with horizontal scroll fallback, and pinned filter pickers above `ScrollView` in Privacy → Network and Disk Analyzer. Refreshed `CleanupCardView` on Dashboard with category-colored icons, relative timestamps, proportional freed-space bars, trigger and deletion-mode chips (`Trash` / `Permanent` / `Mixed`), direct click-to-history navigation, a cleanup count badge, and an empty-state hint, alongside 30 FPS `DiskRingsChartView` animations with Reduce Motion support
- **Live Language Switching in Privacy & 14-Language Parity ([#45](https://github.com/AlexTkDev/MacOSCleaner/issues/45))** — replaced cached localized strings in `PrivacyViewModel` and `TCCDatabaseStatus` with render-time localization (`PrivacyNotice`), cleared stale `errorMessage` on language change so Safari banners and TCC status notices update immediately, removed duplicate `uninstaller_show_in_finder` keys across `.lproj` files, and added duplicate-key tests across all 14 languages

## 3.0.1

Maintenance, performance, and safety release: single-pass Uninstaller indexing, bounded icon/cache memory, Spotlight-off stability, browser and Homebrew protection, external volume support, and live progressive Dashboard scanning.

- **Uninstaller Speed & Memory** — replaced per-app `~/Library` re-enumeration with single-pass `ResidualScanIndex` and a single `pkgutil --pkgs` pass; lazy off-main `AppIconCache` (`RenderGate` max 4 concurrent, 64/128px downsampling, eliminating the ~15 GB icon memory spike); bounded `PlistContentCache` (512 entries) and size caches (4,096 entries); in-process `SecStaticCode` checks; iterative POSIX `fstatat` directory sizing with `SF_DATALESS` skipping and inode cycle protection; bounded concurrent deep scans (max 4) preserving checkbox selections
- **Browser & Data Protection** — exact bundle ID matching (`DeletionPolicy`, `browserSpecs`) preserves Chrome/Chromium extensions, Local Storage, IndexedDB, Cookies, and Login Data during cleanup, PWA uninstall, and browser uninstalls (`VerificationEngine` respects unchecked profiles); browser cleanup limited to exact cache templates per bundle ID
- **Leftovers & Service Guards** — `OrphanScanner` checks Homebrew Cellar/`opt` and `Program`/`ProgramArguments` executables so active `homebrew.mxcl.*`, `homebrew.cask.*`, MacPorts, and Nix services are not flagged; added `tvappservices.*` and shared SDK guards (`io.sentry`, `com.plausiblelabs.crashreporter`, `com.google.keystone`, `com.crashlytics.*`); preserved versioned plist names (e.g. `python3.8`); grouped LaunchAgents/LaunchDaemons under `Launch Agents`; hid duplicate `bundleID` pills
- **Spotlight-Off & Tooling Stability** — `SpotlightMetadata` guards `MDItemCreate` against `nil` when `mdutil -a -i off` is enabled, skips `mdfind` lookups, and shows a Spotlight status banner in Uninstaller; async-signal-safe `CrashSignalHandler`; `xcode-select -p` and `simctl` checks prevent spurious Command Line Tools install prompts
- **External Volumes (`/Volumes/...`)** — discovers symlinked `.app` bundles and writable `<ExternalVolume>/Applications`; enables `.uninstall` and user-selected Disk Analyzer / Duplicate Finder paths on external volumes while blocking volume roots, Time Machine backups, and OS metadata folders (`.Spotlight-V100`, `.Trashes`); reports accurate `failedDeletions` for read-only or ejected volumes
- **Live Progressive Dashboard & Restart Prompts** — live `DiskRingsChartView` updates (`Free`/`Total` capacity, `% Used`, category counters, orbital ring sweeps, 0% animation CPU when idle or with Reduce Motion); post-cleanup restart card (escalating to **Restart Required** after Font Cache resets) and Uninstaller restart banner for system daemons, `.kext`/`.systemextension` bundles, privileged helpers, or hardware plug-ins via the `loginwindow` restart dialog
- **UI & Localization Polish** — `WorkspaceStore` eliminates tab-switch re-scanning; on-demand Disk Analyzer scanning; deduplicated `Review manually` entries in Dynamic Cache Discovery; silenced harmless `EPERM` process-polling noise; completed translations across all 14 languages

## 3.0.0

Privacy Inspector, 48pt Liquid Glass navigation rail, Trash-by-default deletion, and Startup Services signature checks.

- **Privacy Inspector** — new section with three tabs: TCC Permissions (read-only SQLite URI + `tccutil reset`), on-demand Network Snapshot (`proc_pidfdinfo` for current UID, `EPERM` marking for root daemons), and Browser Extensions (Safari, Chrome, Edge, Brave, Arc, Firefox)
- **Navigation Rail** — compact `48pt` Liquid Glass vertical navigation rail (`GlassEffectContainer`) with `⌘1`–`⌘9` shortcuts
- **Trash-by-default** — Cleanup, App Uninstaller, Disk Space Analyzer, Duplicate Finder, and Startup Services move files to macOS Trash via `trashItem(at:)` by default; permanent removal (`removeItem(at:)`) is strictly opt-in
- **Smart Cleanup** — expanded catalog to 2,427 path definitions covering 305 apps and 105 developer toolchains; `.zip` central-directory inspection without mounting for installer images; sibling project marker verification for aged build artifacts; guarded Font Cache reset with confirmation; APFS reclaimable space delta; adaptive debug log panel
- **Forensic Uninstaller** — automatic Dock icon cleanup (`com.apple.dock`) with multi-version protection; inline TCC permission chips on app cards; standalone orphaned residuals cleanup with privilege escalation fallback
- **Startup Services** — BTM Login Items (`sfltool dumpbtm`), `SecStaticCode` signature and notarization checks (`Needs Attention` filter), and disabling/enabling user agents and background monitors
- **Disk Space Analyzer** — symlink skipping, hardlink inode deduplication, and exclusion of `.framework`, `.dSYM`, and document bundles from the Apps category
- **Duplicate Finder** — high-resolution photo previews, middle-truncation path formatting, and Smart Selection actions
- **Apple Intelligence** — read-only Apple Intelligence storage overview in Settings → Automation

## 2.3.0

Forensic uninstaller pipeline, cleanup history, service deletion, and expanded catalog.

- **Forensic Uninstaller** — 30 evidence types across 2,343 cataloged remnant paths; 3-stage pipeline (soft quit → `launchd` bootout → trashing); word-boundary matching; Intel-only app badges
- **Cleanup History** — every cleanup recorded; Dashboard card plus History window (⌘Y) with search and sorting
- **Startup service deletion** — remove third-party LaunchAgents/LaunchDaemons (`launchd` bootout + trash) with confirmation; Show in Finder
- **Expanded catalog** — 2,343 path definitions for 304 apps and 92 toolchains; `catalog_policy.json` build-time validation
- **Base cleanup** — quick base cleanup section (system cache, app logs, browser cache) with additional options and extended scan
- **AI verdicts** — structured on-device classification (safe / caution / danger) with streaming explanations
- **Empty Trash intent** — new App Intent; all mutating intents require system authentication
- **Duplicates redesign** — master-detail split view with Quick Look previews
- **Process safeguards** — `kernel_task`/`launchd` termination blocklist; 3-second graceful app quit during cleanup
- **Maintenance updates** — Touch ID for sudo setup provided as a copyable command (macOS 26 SIP), Spotlight reindex retained
- **Safety hardening** — strict allowed roots, `~/.Trash` protection, permanent delete limited to explicitly selected items
- **Localization** — now 14 languages (added Arabic with RTL, Korean, Polish, Traditional Chinese)

## 2.2.0

Disk Analyzer navigation, orphan scoring, and in-app update notifications.

- **Disk Space Analyzer** — breadcrumb navigation, Quick Look preview, search bar
- **Orphan Scanner** — evidence-based scoring with confidence tiers (Very Likely / Likely / Possible / Unlikely); only Very Likely+ included in results
- **Leftovers tab** — dedicated tab in Uninstaller for browsing and cleaning orphaned residuals
- **Post-uninstall leftovers** — sheet shown after uninstall when residual files remain
- **Project build artifacts** — new opt-in cleanup category with age-based filtering (30–365 days)
- **In-app update notifications** — new update sheet with "Later" and "For This Version" options
- **CommandRunner** refactored for improved reliability

## 2.1.1

System maintenance utilities, faster bulk cleanup, and uninstaller feedback.

- **System Maintenance** — enable Touch ID for `sudo` (PAM) and rebuild the Spotlight index from Settings → General
- **Batched trash operations** — bulk cleanup now prompts for admin authorization at most once per operation; privileged trash moves are batched into a single elevated command
- **Uninstaller** — loading state and progress feedback during uninstallation
- **Developer caching** — improved Ollama model paths and path exclusion logic

## 2.1.0

Siri & Shortcuts automation, duplicate file finder, expanded path database, and redesigned settings.

- **Siri & Shortcuts** — App Intents for cleanup commands, storage status, and scheduled cleanup; individual command toggles and custom Siri phrases in Settings
- **Duplicate File Finder** — exact duplicate detection via staged SHA-256 hashing with smart selection (Keep Oldest/Newest)
- **Expanded database** — 1,770 path definitions for 251 apps and 66 CLI toolchains with path purposes (cache / app data / shared / user content)
- **AI/LLM model stores** — new opt-in category for Ollama, Hugging Face, LM Studio, Jan, mlx, torch and similar tools; review-only, never auto-selected
- **Redesigned Settings** — categorized sidebar (General, Cleanup, Automation, Processes, Advanced, About) with search
- **Uninstaller improvements** — orphan remnant detection, helper-app collapsing, per-app difficulty ratings
- **Dashboard** — new disk usage rings chart
- **Top navigation bar** instead of sidebar
- **Localization** — now 10 languages: English, Deutsch, Español, Français, Italiano, 日本語, Português (Brasil), Русский, Українська, 简体中文

## 2.0.0

Major rewrite with Liquid Glass UI, Apple Intelligence, and new features.

- Redesigned Liquid Glass interface with native macOS aesthetics
- Apple Intelligence integration via FoundationModels (on-device AI)
- Smart Cleanup with 40+ categories and parallel scanning
- Disk Space Analyzer with category filtering
- Deep Application Uninstaller with evidence-based residual detection
- Process Manager with grouped views and safety policies
- Startup Services management
- Full localization: English, Русский, Українська, Español
- SafetyManager protecting critical system paths
- No telemetry, no background processes
- Built with Swift 6 and SwiftUI

## 1.1.x

Bug fixes and minor improvements.

## 1.0.x

Initial public releases.

For the complete changelog, see [GitHub Releases](https://github.com/AlexTkDev/MacOSCleaner/releases).
