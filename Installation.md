## Requirements

- macOS 26.0+
- Apple Silicon (M1 or later)

## Download (DMG)

Download the latest `.dmg` from [GitHub Releases](https://github.com/AlexTkDev/MacOSCleaner/releases/latest).

Open the `.dmg` and drag `MacOSCleaner.app` into `/Applications`.

On macOS 26, Gatekeeper may block the first open ("Apple could not verify MacOSCleaner is free of malware") because the app is ad-hoc signed. Only bypass this for the DMG from the official GitHub Releases page:

1. Move `MacOSCleaner.app` to `/Applications`.
2. Try to open it once, then go to **System Settings → Privacy & Security**, scroll down, click **Open Anyway**, and confirm.
3. Or, in Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/MacOSCleaner.app
```

To verify the downloaded `.dmg` checksum against the SHA-256 digest published on [GitHub Releases](https://github.com/AlexTkDev/MacOSCleaner/releases) and inspect the app signature:

```bash
shasum -a 256 MacOSCleaner.dmg
codesign -dv --verbose=4 /Applications/MacOSCleaner.app
```

## Build from Source

See [[Building from Source]].

## First Launch

The app requests Full Disk Access on first run. This is required to scan system cache directories and read the user TCC database. Follow the instructions in the permissions dialog.
