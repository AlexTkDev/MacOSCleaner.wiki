Startup Services manages programs that launch automatically at login or system boot: LaunchAgents, LaunchDaemons, and BTM Login Items.

## Scan

The scanner reads LaunchAgents and LaunchDaemons from user and system directories, as well as Background Task Management (BTM) Login Items via `sfltool dumpbtm`:

- `~/Library/LaunchAgents`
- `/Library/LaunchAgents`
- `/Library/LaunchDaemons`
- `/System/Library/LaunchAgents`
- `/System/Library/LaunchDaemons`

For each item it reads the label, program path, arguments, and run conditions, and verifies `SecStaticCode` code signatures and notarization status. Program paths are validated against the running system.

## Categories

- **User** — personal services
- **Third-party** — services installed by apps
- **System** — macOS services (hidden by default)
- **Needs Attention** — filter for unsigned, unnotarized, or broken items

## Actions

- **Load** — start the service now
- **Unload** — stop the service now
- **Enable/Disable** — enable or disable user agents and background monitors (`launchctl disable`/`bootout` + process termination). If a service or Login Item belongs to an app that is currently open, it is only disabled from launching at login (`launchctl disable`) and the open app is not closed
- **Show in Finder** — reveal the plist file
- **Delete** — remove a third-party service: `launchd` bootout (skipped if the app is currently open), then the plist is moved to Trash (confirmation required; system services cannot be deleted)

Load, unload, and delete operations require confirmation and show permission prompts where needed.

## Diagnostics

Each service shows its program path, arguments, code signature, and notarization status. Invalid paths and signature issues are highlighted so broken or unverified services can be identified.
