## Requirements

- macOS 26.0+
- Xcode 18+
- [XcodeGen](https://github.com/yonaskolb/XcodeGen)

## Steps

```bash
# Clone the repository
git clone https://github.com/AlexTkDev/MacOSCleaner.git
cd MacOSCleaner/MacOSCleaner

# Generate Xcode project
xcodegen

# Open project
open MacOSCleaner.xcodeproj
```

Use **⌘R** to run, **⌘U** to test, or **Product → Archive** to create a distributable app.

## Configuration

The `project.yml` file defines the project structure. For development, set `DEVELOPMENT_TEAM` to your Apple Developer team in `project.yml` or in Xcode.
