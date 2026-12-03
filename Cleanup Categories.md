Cleanup categories group files of the same kind. The app scans 41 categories under the active Scan Performance mode; scan results are grouped by category and shown with a risk badge.

## Base Cleanup (always available)

- System caches
- User logs
- Browser caches
- Trash (if enabled in settings)

## Extended Categories

**Caches & junk (11)**

- User app caches, App containers, Dotfile caches, Scattered junk (`.DS_Store`), Dynamic cache discovery, Saved Application State, Crash Reporter, iCloud CloudKit Cache, Shared File Lists, DNS Cache, Time Machine Snapshots (thinning)

**Developer (12)**

- Xcode, iOS Simulators, Package managers, Gradle + Maven, Flutter / Dart, Android caches, Android SDK, IDE / Electron caches, Language caches, Swift Package Manager Cache, Carthage Cache, Docker

**Apps & media (9)**

- Messaging / media, Mail Downloads, Photos Cache, Garmin / Fitbit, Steam Cache, Microsoft Teams Cache, Adobe Caches, Chrome Extra Caches, AssetsV2 / iWork Templates

**Review-only (6)**

- Old Backups, iOS Backups, AI Models & LLM Data, Installer Packages, Large files, Project Build Artifacts

LaunchAgents and LaunchDaemons are managed in [[Startup Services]], and orphaned application residuals are scanned in [[Application Uninstaller]] (Leftovers tab).

## Review-Only Categories

Review-only categories (Old Backups, iOS Backups, AI Models & LLM Data, Installer Packages, Large files, Project Build Artifacts) are shown in the preview but **never wiped as a whole** — only items you explicitly select are moved to Trash. `Docker` and `iOS Simulators` also start deselected by default. Direct-command categories (`Package managers`, `Docker`, `iOS Simulators`, `Time Machine Snapshots`, `DNS Cache`) run each tool's native command instead of moving files to Trash.

## Risk Levels

| Badge | Meaning |
|---|---|
| Safe | Temporary data, safe to remove |
| Moderate | May affect app startup speed |
| Dangerous | May reset app preferences or require re-login |
| Protected | System-protected path, cannot be deleted |

## Path Purposes

Every registered path is classified into a purpose that determines how the app may treat it:

| Purpose | Meaning |
|---|---|
| `cache` | Regenerable, cleaned by default |
| `app_data` | Uninstall-only, never touched by cleanup |
| `shared` | Shared with other apps, never automatic |
| `user_content` | Personal content, opt-in only |

The registry database (2,422 paths, 305 apps, 105 toolchains) is described in [[Architecture]]. All deletions move items to macOS Trash (`trashItem(at:)`) by default; permanent removal is strictly opt-in. macOS font and icon caches (`com.apple.fontd`, `com.apple.fontregistry`, `com.apple.ats`, `com.apple.iconservices`, `com.apple.iconservices.store`) and `/Library/Fonts` / `~/Library/Fonts` are blocked during scan and cleanup.
