Features in MacOSCleaner v3.0.0.

## Smart Cleanup

Scans 55+ categories in parallel using a database of 2,427 path definitions covering 305 apps and 105 CLI toolchains. Covers base cleanup (system caches, app logs, browser caches), aged project-local build artifacts (verified by sibling project markers), forgotten installer images (`.dmg`, `.pkg`, `.iso`, and `.zip` central-directory inspection without mounting), local AI models (Claude Code, Ollama, MLX, Hugging Face, WhisperKit), and safe Time Machine snapshot thinning (`thinlocalsnapshots`). Includes review-only categories deselected by default, guarded Font Cache reset with confirmation, APFS reclaimable space delta, adaptive debug log panel, and a cleanup history window (`⌘Y`). See [[Smart Cleanup]].

## Duplicate File Finder

Master-detail split interface (`HSplitView`) with side-by-side group and file inspection. Staged detection pipeline: file size → 4 KB header hash → full SHA-256. Quick Look previews (Space), high-resolution photo previews, middle-truncation path formatting, and smart selection actions (`Select All Duplicates`, `Deselect All`). Moves selected files to Trash by default. See [[Duplicate File Finder]].

## Disk Space Analyzer

Folder drill-down with breadcrumb navigation, honest APFS allocated block sizing (`totalFileAllocatedSizeKey`), symlink skipping, hardlink inode deduplication, recursive category filters (Videos, Audio, Photos, Apps, Documents, Archives — excluding `.framework`/`.dSYM`/document bundles from Apps), and search. Preview files with Quick Look (Space). Dataless iCloud items are skipped for safety. See [[Disk Space Analyzer]].

## Application Uninstaller

Forensic residual detection across 30 evidence types (Bundle ID, Team ID, Spotlight metadata, Launch Services) and 2,427 cataloged remnant paths. 3-stage pipeline: soft quit → `launchd` helper bootout → file trashing. Automatic Dock icon cleanup (`com.apple.dock`) with multi-version protection, inline TCC privacy permission chips on app cards, word-boundary matching, Intel-only app badges, and standalone orphaned residuals cleanup with privilege escalation fallback. See [[Application Uninstaller]].

## Privacy Inspector

Audits user and system TCC permissions (read-only SQLite URI `?mode=ro&immutable=1`) with verified user-permission reset via `tccutil reset`, captures on-demand active socket snapshots via `libproc` (`proc_pidfdinfo`) for current-UID processes alongside static `Info.plist` network indicators, and lists Safari, Chrome, Edge, Brave, Arc, and Firefox extensions with localized name resolution and permission risk classification. See [[Privacy Inspector]].

## Siri & Automation

Five App Intents for Siri, Shortcuts, and Automator: clean developer caches, clean a category, get storage status, run scheduled cleanup, and empty Trash. Sensitive intents require authentication. See [[Siri & Automation]].

## Process Manager

Live CPU and memory monitoring with termination safeguards for critical system processes (`kernel_task`, `launchd`), chunked lazy loading (`LazyVStack`), and configurable refresh/sort settings. Flat or Grouped view. Whitelist and Blacklist prevent accidental termination. See [[Process Manager]].

## Startup Services

Scans LaunchAgents, LaunchDaemons, and BTM Login Items (`sfltool dumpbtm`). Categorizes into User, Third-party, and System services, verifies `SecStaticCode` signatures and notarization (`Needs Attention` filter), supports disabling/enabling user agents and background monitors (`launchctl disable`/`bootout` + process termination), Show in Finder, and safe service removal. See [[Startup Services]].

## Apple Intelligence

On-device AI classification with structured verdicts (safe / caution / danger) and streaming explanations for files, processes, and startup services. Uses `FoundationModels` (requires macOS 26.0+). Fully offline on Apple Silicon. Includes an Apple Intelligence storage overview in Settings → Automation. See [[Apple Intelligence]].

## System Maintenance

Maintenance utilities in Settings → General:

- **Touch ID for sudo** — detects hardware support and current state; provides the command to enable it in Terminal (macOS 26 SIP blocks in-app modification of `/private/etc/pam.d/sudo_local`)
- **Rebuild Spotlight Index** — erases and rebuilds the Spotlight store (`mdutil -E -i on /`), useful when search results are missing or stale

Spotlight reindex requests administrator authorization.

## Dashboard

Shows disk usage activity rings, system info (model, OS, CPU, RAM), cleanup history, and statistics. Recent operations summary with a dedicated History window (⌘Y).

## Localization

The UI is fully translated into 14 languages: English, Русский, Українська, Deutsch, Français, Español, Italiano, 日本語, 简体中文, 繁體中文, 한국어, Polski, Português (Brasil), العربية (with native RTL layout). Dates and byte counts format per language.

## Settings

Modular sidebar with search:

- **General** — theme, language, auto-scan, notifications, Full Disk Access
- **Cleanup** — scan mode, Trash behavior, project build artifacts age threshold
- **Automation** — Siri, Shortcuts/Automator, custom Siri command toggles, Apple Intelligence toggle with model readiness status and storage overview
- **Processes** — refresh interval, sort option
- **Advanced** — related app files, Debug Mode, System Vendors
- **About** — version, links, donations

## Keyboard Shortcuts

`⌘1`–`⌘9` switch sections, `⌘Y` opens cleanup history, `⌘,` opens Settings, `⌘C` copies, `⌘F` searches, `⌘R` rescans, `⌘⌫` deletes.

## Smart Updates

Automatic background check for new versions via GitHub Releases at startup, with an in-app update sheet (Later / remind for this version). Can be checked manually from the app menu.
