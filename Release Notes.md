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
