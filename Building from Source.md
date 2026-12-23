## Requirements

- Xcode 26+
- macOS 26.0+
- XcodeGen

## Steps

```bash
git clone https://github.com/AlexTkDev/MacOSCleaner.git
cd MacOSCleaner/MacOSCleaner
xcodegen
open MacOSCleaner.xcodeproj
```

Run the `MacOSCleaner` scheme. The app requires Full Disk Access to scan system paths.

## Project Generation

The Xcode project is generated from `project.yml` (XcodeGen). Do not edit the `.xcodeproj` directly — edit `project.yml` and regenerate.

## Catalog Validation

A pre-build script (`scripts/generate_cleanup_paths.swift`) validates and packs the private catalog. Maintainer builds require all three source files together in `MacOSCleaner/Resources/`:

- `engine_paths.json`
- `ui_metadata.json`
- `catalog_policy.json`

The script packs them into a binary catalog asset and verifies the asset matches the sources (`--write`, then `--check`). Public builds without these files fall back to the compiled catalog embedded in the app.

Regenerate the project after changing `project.yml`; the build script runs automatically as part of the scheme.

## Tests

The repository includes a unit test target (`MacOSCleanerTests`) covering cleanup (`CleanupCoordinatorTests`), safety (`DataSafetyRegressionTests`), scan resource policies (`ScanResourcePolicyTests`), base M1 hardware emulation (`BaseM1EmulationTests`), AI & MCP process scanning (`AIProcessScannerTests`), process policy, trash, user scan exclusions (`UserScanExclusionsTests`), uninstaller recall and view model (`HomebrewCaskCatalogTests`, `UninstallerNonCatalogRecallTests`, `UninstallerViewModelTests`), Privacy localization (`PrivacyTests`), and localization completeness with duplicate-key checks (`LocalizationCompletenessTests`). Run tests with `⌘U` in Xcode. For local UI testing on higher-core Macs, launch with `-simulateHardware baseM1` in Debug builds to emulate a base Apple M1 profile.

## Code Signing

`project.yml` uses `CODE_SIGN_STYLE: Automatic` with an empty `DEVELOPMENT_TEAM`; official builds published on GitHub Releases are ad-hoc signed. Set `DEVELOPMENT_TEAM` and your signing configuration in `project.yml` if you distribute signed builds yourself.
