The Privacy Inspector audits app permissions, active network sockets, and browser extensions on demand without background monitoring.

## Tabs

### TCC Permissions

Inspects macOS Transparency, Consent, and Control (TCC) grants for apps across Camera, Microphone, Screen Recording, Accessibility, Full Disk Access, Contacts, Calendar, Photos, and other protected services.

- Reads user (`~/Library/Application Support/com.apple.TCC/TCC.db`) and system (`/Library/Application Support/com.apple.TCC/TCC.db`) databases using a read-only SQLite URI (`?mode=ro&immutable=1`)
- **Full Disk Access required** for reading the user `TCC.db`; access status is evaluated per domain (`Full` / `Partial` / `None` via `FDAAccessMatrix`). Without it, the tab shows a prompt to grant access (rendered via `PrivacyNotice` so status text updates immediately on language change)
- **System `TCC.db`** is protected by System Integrity Protection (SIP) and is read-only
- **Resetting permissions** — user-level entries can be reset via `tccutil reset`, clearing the decision so the app prompts again on next use (it does not permanently block future prompts)

### Network Snapshot

Captures an on-demand snapshot of active network sockets alongside static `Info.plist` network capability indicators.

- Uses `libproc` (`proc_pidfdinfo`) for processes owned by the current user (`UID`)
- System and root daemons are explicitly marked as restricted (`EPERM`) because non-root inspection cannot read their file descriptors
- No background daemon, continuous monitor, or packet capture is used
- Filter controls remain pinned above the scrollable list

### Browser Extensions

Lists installed extensions across Safari, Google Chrome, Microsoft Edge, Brave, Arc, and Firefox.

- Resolves localized extension names and classifies permission risk
- **Safari** — queried via `pluginkit` with `.appex` bundle fallback
- **Chromium & Firefox** — read from browser profile directories; if macOS denies access to a profile directory, `BrowserExtensionScanner.scanAllWithStatus` reports the blocked browsers (`deniedBrowsers`) instead of silently showing an empty list
- **Read-only inspection** — clicking an extension opens the browser's extension management page (using an Automation script for Chromium browsers, with clipboard URL fallback if Automation permission is denied) so you can disable or remove it in the browser. Extension banners and error states localize at render time (`PrivacyNotice`) and clear stale errors on language change

## Uninstaller Integration

Application cards in the [[Application Uninstaller]] display inline TCC permission chips. Clicking a chip jumps directly to the Privacy Inspector filtered by that app's Bundle ID.
