## Navigation

The app uses a compact `48pt` Liquid Glass navigation rail with 9 sections: Dashboard, Cleanup, Disk Space, Duplicates, Uninstaller, Processes, Startup Services, Privacy, and Settings. Switch sections with the rail or `⌘1`–`⌘9`.

## Dashboard

Shows live progressive disk usage rings (**Used**, **Free**, **Purgeable** with a direct **Clean** button, Finder-matching **Available**, `% Used`, volume name/filesystem, **Manage Storage** link, and category counters), system info, cleanup statistics, and recent operations (`CleanupCardView` with category-colored icons, relative timestamps, proportional freed-space bars, deleted share of the scanned scope, top two breakdown items, deletion-mode chips, and click-to-history navigation). Press `⌘Y` to open the full cleanup history. This is the default landing page.

## Scan Performance

On first launch, MacOSCleaner selects `Economy` or `Power` mode under **Settings → Cleanup → Scan Performance** based on your Mac's CPU and memory. When `Economy` is auto-selected, a one-time banner appears on your first visit to Cleanup, Disk Space, Duplicates, or Uninstaller with a link to **Open Settings**. Both modes produce identical scan results; only CPU priority and parallelism differ.

## Smart Cleanup

1. Go to **Cleanup** in the navigation bar
2. The **Ready to Clean** idle screen shows four base category cards (system cache, app logs, browser cache, and Trash reflecting its live Settings state)
3. Toggle additional options you want (`.DS_Store` files, Time Machine Snapshots)
4. Click **Start Scan** for an extended scan of all 41 categories
5. Review results — each category shows a risk badge (Safe, Moderate, Dangerous, Protected). **Select All** checks only Safe and Rebuildable categories and never selects User Data
6. Select items to remove (risky and personal-content groups start unselected)
7. Click **Clean Now** (a post-cleanup restart recommendation card is shown when recommended)

## Disk Space Analyzer

1. Go to **Disk Space** (`⌘3`)
2. Select a folder (including user-selected folders on external volumes) or drop one onto the idle screen's drag-and-drop card / **Quick Locations**, then start the on-demand scan
3. Drill down with breadcrumbs, filter by category, press Space for Quick Look, or move items to Trash (nested deletes update the list and parent sizes immediately)

## Find Duplicate Files

1. Go to **Duplicates**
2. Choose a folder (Home, Downloads, Documents, or custom, including explicitly selected external volumes) or drop one onto the idle screen / **Quick Locations**
3. Click **Start Scan**
4. Review duplicate groups side-by-side in the split view (**APFS Clone** and **Hardlink** badges show shared blocks); press Space for Quick Look
5. Adjust selection with smart strategies (Keep Oldest by default), then move selected copies to Trash (files are re-hashed before removal and one intact copy always stays)

## Uninstall an App

1. Go to **Uninstaller**
2. Select an app from the list (including writable external `/Volumes/.../Applications`) or drag an `.app` bundle onto the drop zone. Sort by size, last-used date, or name; filter by **All**, **Unused** (3/6/12 months), or **Intel / Rosetta**
3. Wait for the deep scan to finish (a status banner appears if Spotlight indexing is disabled)
4. Review related files grouped by confidence tier
5. Click **Uninstall** (bundle-first removal with a single admin prompt if needed), or use **Reset App Data** to clear selected data while keeping the `.app`
6. If leftover files remain, the post-uninstall leftovers sheet appears; if system daemons or extensions were removed, a restart banner is offered

## Automate Cleanup

Six Siri, Shortcuts, and Automator commands are available, including Empty Trash and Reclaim Orphaned AI & MCP Memory. See [[Siri & Automation]] for available commands and settings.

## Process Manager

The process list updates on launch. Use the toolbar to switch between Flat and Grouped view, sort by CPU/memory/name/threads, or manage whitelist/blacklist. Critical system processes cannot be terminated. When orphaned AI coding-agent or MCP subprocesses are detected, an **AI & MCP Orphans** filter pill appears automatically.

## Startup Services

Scan detects LaunchAgents, LaunchDaemons, and BTM Login Items. Use the toggle to enable/disable or load/unload a service, **Needs Attention** to filter unsigned or unnotarized items, Show in Finder to reveal the plist, or delete a third-party service (confirmation required). Disabling or removing a service keeps any currently open regular app running. Services are categorized as User, Third-party, or System.

## Privacy Inspector

Go to **Privacy** (`⌘8`) to inspect TCC permissions, capture an on-demand active socket snapshot, or review installed browser extensions across Safari, Chrome, Edge, Brave, Arc, and Firefox.
