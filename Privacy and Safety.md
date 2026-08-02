## No Telemetry

The app performs no network activity except:

- Checking for updates against the GitHub Releases API (at startup, with a manual menu item)
- Optional link checks in the about window

No usage statistics, crash reports, or personal data are ever collected or transmitted.

## Local Processing

All scanning, hashing, and analysis happens locally:

- Cleanup scans read local filesystem metadata only
- Duplicate detection hashes files with CryptoKit on-device
- Apple Intelligence explanations use the on-device `FoundationModels` API — no data leaves the machine

## Deletion Safety

- Files are moved to Trash (recoverable), never permanently deleted, unless "Empty Trash During Cleanup" is enabled
- `SafetyManager` blocks deletion of critical paths: `/System`, `/usr`, `/bin`, `/sbin`, `/etc`, `/var`, `/Applications` (core apps), `~/.ssh`, `~/.gnupg`, `~/Library/Keychains`, the running app bundle, and more
- Symlinks are resolved and validated immediately before deletion
- Script and configuration files are never executed

## Consent

Nothing is deleted without explicit user action:

- Risky categories are pre-unselected; personal-content categories (orphaned remnants, old backups, AI model stores, installer packages, Messages attachments) require explicit opt-in
- Uninstall requires confirmation of the file list
- Process termination and service load/unload require confirmation
- Admin password is requested when elevated paths are involved

## Permission Model

The app asks for the minimum permissions it needs:

- **Full Disk Access** — required to scan system cache directories
- No network permissions are requested
- No background daemons or launch agents are installed

## Data on Disk

The app stores only settings (UserDefaults) and scan history. No user file content is stored or copied.
