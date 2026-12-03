## Code of Conduct

Be respectful and constructive. Harassment or discriminatory behavior is not tolerated.

## Getting Started

1. Fork the repository
2. Create a branch: `feature/your-feature`
3. Make your changes
4. Run the build and verify nothing is broken
5. Open a pull request

## Development Workflow

- The Xcode project is generated with XcodeGen — edit `project.yml`, not the `.xcodeproj`
- Build the `MacOSCleaner` scheme and run the app
- Keep changes focused: one feature per PR
- Follow the existing code style (Swift 6, actors for shared state, no global mutable state)

## What to Work On

Check the [issues page](https://github.com/AlexTkDev/MacOSCleaner/issues) and the [[Roadmap]] for open work. Good first issues are labeled accordingly.

## Testing

The repository includes a unit test target (`MacOSCleanerTests`). Run it with `⌘U` in Xcode. Covered areas include cleanup options and trash behavior, safety path validation, process safety policy, uninstaller scanning, and localization completeness. Also verify manually:

- Run a cleanup scan and confirm results are grouped and risk-rated correctly
- Uninstall a test app and confirm residual detection
- Run a duplicate scan and confirm staging/hashing progress

## Localization

Translations live in `Resources/` (`.lproj` / `Localizable.strings`). `LocalizationCompletenessTests` guards against both missing keys and duplicate keys across all 14 languages. Add or fix strings in your language; a PR with a completed locale is always welcome.

## License & CLA

The project is dual-licensed: **GPL-3.0 + Commons Clause 1.0**. See [LICENSE](https://github.com/AlexTkDev/MacOSCleaner/blob/release/LICENSE).

Before your contribution can be merged you must sign the Contributor License Agreement ([CLA.md](https://github.com/AlexTkDev/MacOSCleaner/blob/release/CLA.md)). By signing it you agree to grant the project the rights needed to distribute your changes under the project license, and confirm you own the work you contribute.
