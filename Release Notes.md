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
