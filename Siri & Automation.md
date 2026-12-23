## Siri & Automation

MacOSCleaner exposes its cleanup capabilities through **App Intents**, making them available to Siri, Shortcuts, and Automator.

## Commands

### Clean Developer Caches

Removes Xcode, package manager, and Docker caches.

```text
"Clean developer caches in [MacOSCleaner]"
```

Parameters: target component (Xcode, Package Managers, Docker, All), Confirm Deletion, Dry Run Mode.

### Clean Category

Cleans a specific category:

```text
"Clean files in [MacOSCleaner]"
```

Supported categories: App Caches, System Caches, User Logs, Xcode, Browser Caches, Time Machine Snapshots, Large Files. Parameters: Confirm Deletion, Dry Run Mode.

### Get Storage Status

Reports free and used disk space, plus Trash size:

```text
"Get storage status in [MacOSCleaner]"
```

### Run Scheduled Cleanup

A restricted cleanup for unattended use:

```text
"Run scheduled cleanup in [MacOSCleaner]"
```

- Runs only safe categories (app caches, user logs, system caches, browser caches)
- Has a `dryRun` parameter to preview what would be cleaned
- Never runs orphan detection or any heuristic uninstall logic unattended
- Trash is not emptied
- No confirmation dialog is shown; the intent runs silently with the configured safe categories

### Empty Trash

Empties the macOS Trash:

```text
"Empty Trash in [MacOSCleaner]"
```

Parameters: Confirm Deletion, Dry Run Mode. Permanently empties the entire macOS Trash.

### Reclaim Orphaned AI & MCP Memory

Finds and terminates orphaned MCP servers, IDE workers, and optionally idle CLI AI agents (`CleanOrphanedAIAgentsIntent`):

```text
"Reclaim AI memory in [MacOSCleaner]"
"Clean orphaned MCP servers with [MacOSCleaner]"
```

Parameters: `Include Idle CLI Agents` (default `false`), `Dry Run Mode` (default `false`). Uses the idle threshold from **Settings → Processes** and the process whitelist. When `Include Idle CLI Agents` is enabled, `SIGKILL` is disabled for that run. Reclaimed memory is logged to history.

## Authentication

All mutating intents (`CleanDeveloperCachesIntent`, `CleanCategoryIntent`, `RunScheduledCleanupIntent`, `EmptyTrashIntent`, `CleanOrphanedAIAgentsIntent`) declare `.requiresAuthentication` — the system asks for your password or biometrics before running them.

## Settings

In Settings → Automation:

- **Siri / Shortcuts / Automator** — enable all commands with one toggle; a button opens the Shortcuts app
- Per-command toggles to enable or disable individual commands
- **Custom Siri Commands** — add your own phrases; define the command, arguments, and whether it needs confirmation
- **Apple Intelligence** — toggle AI explanations with a model readiness status and refresh control (see [[Apple Intelligence]])

## Behavior

Each command runs the real cleanup engine with the same safety rules as the UI: dangerous categories are excluded from automatic runs, and deletions go to Trash. Confirmation is requested for commands that modify the system, unless the custom command is defined without it.
