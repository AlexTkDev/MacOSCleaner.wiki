## No Telemetry

The app performs no network activity except:

- Checking for updates against the GitHub Releases API (at startup, with a manual menu item)
- Optional link checks in the about window

No usage statistics, crash reports, or personal data are ever collected or transmitted. Scanning runs entirely locally.

## Local Processing

All scanning, hashing, and analysis happens locally:

- Cleanup scans read local filesystem metadata only
- Duplicate detection hashes files with CryptoKit on-device
- Apple Intelligence verdicts use the on-device `FoundationModels` API — no cloud relay (no Private Cloud Compute, no third-party APIs)

## Deletion Safety

- Cleanup, App Uninstaller, Disk Space Analyzer, Duplicate Finder, and Startup Services move files to macOS Trash via `trashItem(at:)` (executed off `@MainActor` via `BlockingIO`) by default for recoverable deletion; direct-command categories (package managers, Docker, simulator runtimes, DNS flush, Time Machine thinning) run each tool's native command instead of moving files to Trash
- Permanent removal (`removeItem(at:)`) is strictly opt-in via "Bypass Trash on Uninstall" or "Empty Trash During Cleanup" in Settings → Cleanup (both show irreversible-deletion warnings)
- Wholesale Trash deletion is disabled — permanent deletion applies only to items explicitly selected in the current session
- `~/.Trash` itself is never deleted
- `SafetyManager` enforces strict allowed roots and blocks critical paths: `/System`, `/usr`, `/bin`, `/sbin`, `/etc`, `/var`, `~/.ssh`, `~/Documents`, `~/Desktop`, `.env`/`.npmrc`/`.yarnrc`/`.pypirc`, IDE settings (`.vscode`, `.idea`, `.zed`), Finder sidebar favorites (`FavoriteItems.sfl3` / `.sfl4`), the running app bundle, and more
- **External volume guards** — Cleanup never auto-targets `/Volumes` roots. Uninstaller, Disk Space Analyzer, and Duplicate Finder act only on user-selected external paths while blocking volume roots, Time Machine backups, and OS metadata folders (`.Spotlight-V100`, `.Trashes`); read-only or ejected volumes report explicit deletion failures instead of silently succeeding
- **Browser & service guards** — browser cleanup uses exact cache templates per bundle ID (`DeletionPolicy`, `browserSpecs`), and Uninstaller preserves Chrome/Chromium extensions, Local Storage, IndexedDB, Cookies, and Login Data unless explicitly checked. `OrphanScanner` checks Homebrew Cellar/`opt` and executable targets so active Homebrew, MacPorts, and Nix services, `tvappservices.*` containers, and shared SDKs (`io.sentry`, `com.plausiblelabs.crashreporter`, `com.google.keystone`, `com.crashlytics.*`) are not falsely flagged
- **Font & icon cache protection** — the `atsutil` Font Cache cleanup category was removed in v3.1.0 to prevent font and icon rendering corruption. `SafetyManager.isProtectedFontOrIconPath` blocks macOS font/icon caches (`com.apple.fontd`, `com.apple.fontregistry`, `com.apple.ats`, `com.apple.iconservices`, `com.apple.iconservices.store`) and `/Library/Fonts` / `~/Library/Fonts` during both scan and cleanup
- **Per-user Darwin directory guards (`DarwinUserDirectories`)** — resolves per-user `…/C`, `…/T`, and `…/X` directories alongside `NSTemporaryDirectory()`. `FileSystemContext` allows current-user `…/C` and `…/X` for Uninstaller inspection, while `SafetyManager` protects `/var/folders`, `/private/var/folders`, root `…/C`/`…/X` directories, all `…/C`/`…/X` paths during Cleanup, and `com.apple.*` entries during Uninstall
- **Accurate cancellation logging** — cancelling a cleanup run preserves completed categories and already-freed bytes (`freedBytesTally`), records `.trash` vs `.permanent` transaction modes when cancelled before emptying Trash, and writes a single category record even when interrupted mid-category
- Symlinks are resolved and validated immediately before deletion, and dataless iCloud items (`SF_DATALESS`) are skipped during sizing and scanning
- Script and configuration files are never executed

## Scanning Is Non-Destructive

Scanning never terminates running applications or modifies files. When cleanup must close apps, they are asked to quit gracefully with a 3-second deadline before any force-termination is considered.

## Consent

Nothing is deleted without explicit user action:

- Risky categories are pre-unselected; review-only categories (`Old Backups`, `iOS Backups`, `AI Models & LLM Data`, `Installer Packages`, `Large files`, `Project Build Artifacts`) never run as a whole — only explicitly selected items are moved to Trash
- Uninstall requires confirmation of the file list
- Process termination, service load/unload, and service deletion require confirmation
- Admin password is requested when elevated paths are involved

## Permission Model

The app asks for the minimum permissions it needs:

- **Full Disk Access** — required to scan system cache directories and read the user TCC database in [[Privacy Inspector]]. Guidance is shown if access is later revoked, and can be dismissed permanently
- **Automation (optional)** — used only when clicking a Chromium extension in Privacy Inspector to open its exact management tab (falls back to copying the URL if denied)
- No network permissions are requested
- No background daemons or launch agents are installed
- Privacy Inspector runs strictly on demand: TCC databases are opened read-only (`?mode=ro&immutable=1`), and `proc_pidfdinfo` network snapshots only inspect sockets owned by the current user (`UID`)

## Data on Disk

The app stores only settings (UserDefaults), scan history, and cleanup records. No user file content is stored or copied.
