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
- **User scan exclusions (`UserScanExclusions`)** — folders and volumes added in **Settings → Cleanup** are honored by Cleanup, Disk Analyzer, Duplicates, and Uninstaller / Leftovers
- **Uninstaller bundle-first & review guards** — `.app` bundles are removed before related data, Dock icon, or receipt; `LeftoverReviewClassifier` and `VendorSharedData` keep licenses, game saves, keys/credentials, VM disks, documents, databases, and vendor-shared files unchecked with a stated reason
- **Duplicate re-hash & APFS guards** — files are re-hashed before deletion, changed files are skipped, at least one intact copy always stays, and `APFSStorageIdentity` avoids overcounting shared clone or hardlink blocks
- **Virtualization, AI/IDE & dev guards** — `VirtualizationAppProfile` isolates Docker Desktop, OrbStack, Podman Desktop, Rancher Desktop, Apple Container (macOS 26+), Parallels, VMware Fusion, VirtualBox, UTM, Multipass, QEMU, Vagrant, Tart, Lima, Colima, Finch, Kiri, and local Kubernetes (external VM data stays opt-in; `kubeconfig` is excluded from Docker cleanup). Protects VS Code `User/workspaceStorage`, AI agent config/project directories, `User/` folders for forks (Antigravity, Trae, Kiro, VSCodium, Zed threads/db/extensions), MCP configs/secrets, symlinks in AI model folders, TablePlus favorites, Poetry virtualenvs, Bun `links/`, Postman `Partitions`/IndexedDB/Local Storage, DBeaver `workspace6`, Epic manifests, SwiftPM security/config, `mise` state/installs, and Unity `.ulf` licenses
- **AI & MCP process inspection privacy** — `AIProcessScanner` uses Darwin `libproc` and `sysctl(KERN_PROCARGS2)` to read only `argc/argv` and never `envp`, so API keys and tokens are never read. `AIProcessTerminator` verifies `pbi_start_tvsec` before signaling to prevent PID reuse
- Symlinks are resolved and validated immediately before deletion, and dataless iCloud items (`SF_DATALESS`) are skipped during sizing and scanning
- Script and configuration files are never executed

## Scanning Is Non-Destructive

Scanning never terminates running applications or modifies files. When cleanup or uninstall must close apps, `AppQuitter` asks them to quit gracefully (10-second timeout) and never force-quits them; if an app stays open, uninstall stops without deleting anything. Disabling or removing a Startup Service also keeps currently open regular apps running.

## Consent

Nothing is deleted without explicit user action:

- **Select All** in Smart Cleanup checks only Safe and Rebuildable categories and never selects User Data (`iOS Backups`, `Large files`, `Time Machine Snapshots`, `AI Models & LLM Data`, `Installer Packages`); the `iOS Backups` parent checkbox cannot bulk-select all backups at once, and `Large files` start unchecked. `Old Backups` and `Project Build Artifacts` also require explicit item selection
- Uninstall requires confirmation of the file list
- Process termination, service load/unload, and service deletion require confirmation
- Admin password is requested when elevated paths are involved (batched into a single prompt for root-owned `.pkg`/App Store bundles, system `LaunchDaemons`, and `pkgutil --forget`)

## Permission Model

The app asks for the minimum permissions it needs:

- **Full Disk Access** — required to scan system cache directories and read the user TCC database in [[Privacy Inspector]]. `FDAAccessMatrix` checks Safari, Mail, Messages, iOS Backups, App Containers, and system TCC independently and reports **Full**, **Partial**, or **None**. The permissions window supports drag-and-drop and **Show in Finder**, explains how to remove and re-add the entry after ad-hoc signed updates, and re-prompts if previously granted access drops after an update
- **App Management (macOS 26+)** — required by macOS for removing certain `.app` bundles from `/Applications` even when Full Disk Access is granted. `TrashError` alerts link directly to **App Management** settings when missing
- **Automation (optional)** — used only when clicking a Chromium extension in Privacy Inspector to open its exact management tab (falls back to copying the URL if denied)
- No network permissions are requested
- No background daemons or launch agents are installed
- Privacy Inspector runs strictly on demand: TCC databases are opened read-only (`?mode=ro&immutable=1`), and `proc_pidfdinfo` network snapshots only inspect sockets owned by the current user (`UID`)

## Data on Disk

The app stores only settings (UserDefaults), scan history, and cleanup records. No user file content is stored or copied.
